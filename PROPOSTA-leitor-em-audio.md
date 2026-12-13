# Proposta: leitor em áudio no Tourne la page

> **Rascunho para leitura.** Nenhum código foi alterado, nenhuma issue foi criada e nada foi commitado.
> Este arquivo está solto na raiz do projeto só para você abrir e ler. Se decidir seguir, o caminho do
> Big Bang é registrar como **"Ideia: leitor em áudio"** (`bb-refinar-backlog`), e este texto vira o ponto
> de partida do refinamento. Depois pode ser apagado.
>
> Data: 2026-11-16. Tudo que está marcado como **(verificar)** é algo que eu não confirmei e precisa de
> teste ou de leitura da documentação oficial antes de virar decisão.

---

## 1. O que é

Um botão **Ouvir** no leitor: o app lê o livro em voz alta a partir da posição atual, com play/pausa,
velocidade, próxima/anterior frase, e continua de onde parou. Sem sair do computador do usuário, em
linha com o que o README promete ("Sua biblioteca fica no seu computador").

## 2. O que o projeto já tem (e o que falta)

| Ponto | Situação hoje |
|---|---|
| Texto do livro | `epub-core` entrega `Chapter { title, text }`: **texto puro por capítulo**. Serve para ler em voz alta. |
| Idioma do livro | `BookMetadata.language` (opcional). Serve para escolher a voz (pt-BR, en...). |
| Posição de leitura | Já existe progresso por livro no `storage` (SQLite). Falta uma posição **de áudio** (capítulo + frase). |
| Destacar a frase lida | Precisa mapear frase -> posição na tela. Depende do item **"Renderização semântica completa"** do roadmap. Dá para entregar sem isso (só ouvir), e destacar depois. |
| Interface | Iced 0.14. Os controles de áudio entram como uma barra no leitor. |
| Regras do projeto | Dependência nova passa por `bb-nova-tecnologia` **antes** de instalar. Mudança entra por branch e PR, nunca direto na `develop`. |

## 3. As duas opções que você achou interessantes

### Opção 1: voz do sistema (crate `tts`)

Usa o sintetizador que já vem no sistema operacional.

| | |
|---|---|
| **Como funciona** | A crate `tts` fala com SAPI/WinRT (Windows), AVFoundation (macOS) e speech-dispatcher (Linux). **(verificar versão e licença atuais)** |
| **Vantagens** | Offline. Zero download. Leve (poucos KB no binário). Rápido de entregar. Sem problema de licença de voz. |
| **Desvantagens** | A qualidade **muda por sistema**. Windows e macOS costumam ter boas vozes em pt-BR. No Linux o padrão (espeak-ng) soa robótico, e é preciso o `speech-dispatcher` instalado. |
| **Risco técnico** | Pausar/retomar e avisar "terminei esta frase" **variam por plataforma**. **(verificar na spike)** A estratégia segura é falar **uma frase por vez** e avançar quando o sistema avisar o fim. |
| **Esforço** | Pequeno a médio. |

### Opção 2: voz neural local (Piper)

Voz de boa qualidade, gerada no próprio computador por um modelo baixado uma vez.

| | |
|---|---|
| **Como funciona** | Um modelo neural (formato ONNX) transforma texto em áudio no CPU. O app baixa o modelo da voz na primeira vez. |
| **Vantagens** | Qualidade bem acima do `espeak`, **igual em todos os sistemas**, 100% offline. |
| **Desvantagens** | Modelo de dezenas de MB por voz. Mais CPU e mais RAM. Integração maior em Rust. Gerar o áudio de uma frase leva tempo, então é preciso gerar **a próxima enquanto toca a atual**. |
| **Atenção à licença** | O projeto é **MIT**. O Piper mais novo foi publicado sob **GPL (verificar)**, o que pode ser incompatível se for ligado ao app. Alternativa a avaliar: rodar os mesmos modelos por um runtime ONNX com licença permissiva (por exemplo, sherpa-onnx, **verificar**). Além disso, **cada voz tem a sua própria licença** e algumas restringem o uso comercial. |
| **Esforço** | Médio a grande. |

### Comparação direta

| Critério | 1. Voz do sistema | 2. Piper local |
|---|---|---|
| Funciona offline | Sim | Sim |
| Qualidade em pt-BR | Depende do sistema | Boa e uniforme |
| Peso no app | Mínimo | Modelo extra por voz |
| Download extra | Não | Sim, na primeira vez |
| Risco de licença | Baixo | **Médio, verificar** |
| Tempo para entregar | Menor | Maior |
| Combina com "dados locais" do README | Sim | Sim |

## 4. Recomendação

**Entregar em dois épicos, na mesma arquitetura**, assim a opção 2 entra sem refazer nada:

1. **Épico A: Ouvir com a voz do sistema.** Controles, posição, velocidade, retomar. Resolve o uso
   no dia a dia e valida a arquitetura.
2. **Épico B: Voz neural local (Piper ou equivalente).** Entra como **segundo motor** escolhido nas
   preferências, atrás de uma *feature flag* (o Big Bang já prevê `flags.toml`).

A peça que permite isso é uma **interface de motor de voz** (um `trait` em Rust). O app fala com a interface,
e cada motor é uma implementação. Trocar de motor vira configuração.

## 5. Arquitetura sugerida

```
crates/
  epub-core/      (já existe)  -> Chapter { title, text }
  storage/        (já existe)  -> + tabela de posição de áudio
  speech-core/    (NOVA)       -> sem Iced, só lógica e testes
      segmenter   : texto -> frases (pontuação, abreviações, idioma)
      queue       : fila de frases, avançar/voltar, velocidade
      engine      : trait SpeechEngine { speak, pause, resume, stop, on_finished }
      engines/
         system   : implementação com `tts`        (Épico A)
         piper    : implementação neural local     (Épico B)
app/
  reader/         -> barra de controles + ligação com speech-core
```

Pontos de desenho:

- **Segmentar em frases** é o coração. Português tem "Sr.", "Dra.", "p. 23", reticências e diálogos com
  travessão, então o segmentador precisa de testes com trechos reais (Dom Casmurro, Brás Cubas, que já
  estão em `~/Downloads/epub/`).
- **Uma frase por vez**: simples de pausar, voltar e destacar, e funciona igual nos dois motores.
- **Posição de áudio salva** (capítulo + índice da frase) no SQLite, para retomar mesmo fechando o app.
- **Idioma por livro**: usa `BookMetadata.language`. Sem ele, perguntar ou usar a preferência geral.
- **Teclas de mídia / MPRIS** (play/pause do teclado e do fone): desejável, fica para depois.
- **Não bloquear a tela**: o áudio roda em uma thread própria, e a interface só recebe eventos.

## 6. Quebra em tarefas (esboço, para o refinamento)

**Épico A: Ouvir com a voz do sistema**

1. Spike: provar `tts` em Windows, macOS e Linux (fim de frase, pausa, velocidade). **Decide se a ideia de "uma frase por vez" se sustenta.**
2. `speech-core`: segmentador de frases + testes com os EPUBs de exemplo.
3. `speech-core`: fila, play/pausa/anterior/próxima, velocidade.
4. Motor `system` implementando o `trait`.
5. `storage`: salvar e retomar a posição de áudio.
6. Interface: barra de controles no leitor (Iced), com tema e acessibilidade.
7. Aviso amigável no Linux quando faltar o `speech-dispatcher`.
8. Documentação e testes de aceite.

**Épico B: Voz neural local**

1. Spike de licença e runtime (Piper GPL x alternativas permissivas, licença de cada voz).
2. Gerenciador de vozes: baixar, verificar checksum, guardar no diretório de dados.
3. Motor `piper` com geração antecipada da próxima frase.
4. Preferências: escolher motor e voz. Feature flag desligada até homologar.

**Depois (separado):** destacar a frase lida na tela, que depende da renderização semântica do roadmap.

## 7. Riscos e perguntas em aberto

| # | Pergunta ou risco | Quando resolver |
|---|---|---|
| 1 | O `tts` entrega "terminou a frase" de forma confiável nas 3 plataformas? | Spike do Épico A |
| 2 | Pausar/retomar funciona ou precisa reiniciar a frase? | Spike do Épico A |
| 3 | No Linux, exigir `speech-dispatcher` é aceitável, ou o app precisa ter uma voz embutida? | Antes do Épico A |
| 4 | Licença do Piper e de cada voz é compatível com MIT e com uso comercial? | Spike do Épico B |
| 5 | Qual o consumo de CPU/RAM do Piper em máquinas fracas? | Épico B |
| 6 | Livros com capítulos enormes, tabelas, notas de rodapé e poesia: como ler? | Refinamento |
| 7 | Ler o título do capítulo antes do texto? Ignorar sumário e copyright? | Refinamento |
| 8 | Acessibilidade: isso conversa com o item "Acessibilidade e seleção por teclado" do roadmap? | Refinamento |

## 8. O que **não** está incluído

- Nenhuma voz em nuvem (ElevenLabs, Google, Azure). Mandaria o texto do livro para fora e contradiz o README.
- Exportar o livro como arquivo de áudio (MP3/M4B). Pode ser uma ideia futura, mas é outro recurso.
- Destaque da frase na tela (depende da renderização semântica).

## 9. Próximos passos, se você aprovar

1. Você diz **"Ideia: leitor em áudio"** e eu registro no backlog pelo fluxo do Big Bang.
2. Refinamos este documento no `bb-refinar-backlog` (perguntas da seção 7).
3. A primeira tarefa concreta é a **spike do `tts`** (Épico A, item 1), que é pequena e responde as dúvidas 1 e 2.
