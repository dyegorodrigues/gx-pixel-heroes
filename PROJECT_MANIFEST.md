# PROJECT MANIFEST — GX Pixel Heroes

## Propósito

Este arquivo registra as decisões centrais do projeto GX Pixel Heroes para servir como fonte permanente de verdade sobre a direção de arte, o pipeline de produção e a organização dos mascotes.

## Visão do projeto

GX Pixel Heroes é um sistema de mascotes evolutivos em pixel art moderna, pensado para um aplicativo com identidade visual consistente, escalável e fácil de manter.

O foco do projeto é:
- consistência visual entre dezenas ou centenas de personagens;
- leitura forte em miniatura;
- estilo premium, vibrante e amigável;
- fluxo simples de produção para uso com IA;
- organização de arquivos e metadados para fácil integração com o app.

## Decisão de estilo

O estilo oficial é:

**Modern High Detail Pixel Art**

Características obrigatórias:
- pixel art moderna com acabamento refinado;
- referência estética inspirada em sprites premium de arcade e pixel art indie moderna;
- contorno escuro consistente;
- paleta saturada e viva;
- sombras volumétricas;
- iluminação superior esquerda;
- PNG com fundo transparente;
- boa definição sem perder a textura pixelada.

## Referências obrigatórias

Toda nova geração deve considerar:
1. As três imagens de referência de estilo.
2. O sprite mestre aprovado do mascote.
3. A Bíblia Visual do projeto.

As referências de estilo servem para manter:
- linguagem visual;
- densidade de pixels;
- acabamento;
- saturação;
- sensação geral do universo.

O sprite mestre serve para manter:
- identidade do mascote;
- silhueta;
- proporção;
- continuidade evolutiva.

## Regra de produção

Nenhum mascote deve ser aprovado sem:
- imagem original de referência;
- sprite mestre revisado;
- evolução em sequência;
- metadata.json preenchido;
- PNG transparente;
- nomenclatura padronizada.

## Estrutura de pastas

Estrutura oficial por mascote:

```text
Mascote_001/
├── 00_reference_original.png
├── 01_egg.png
├── 02_baby.png
├── 03_juvenile.png
├── 04_hero.png
├── 05_divine.png
├── preview.png
├── metadata.json
└── README.md
```

## Convenção de nomes

- `Mascote_001`
- `Mascote_002`
- `Mascote_003`

Arquivos sempre em minúsculas com underscores:
- `00_reference_original.png`
- `01_egg.png`
- `02_baby.png`
- `03_juvenile.png`
- `04_hero.png`
- `05_divine.png`

## Pipeline oficial

1. Receber a imagem base.
2. Definir ou remasterizar o sprite mestre.
3. Aprovar o sprite mestre.
4. Gerar as evoluções.
5. Validar consistência.
6. Exportar PNG transparente.
7. Registrar metadata.
8. Salvar tudo na pasta do mascote.

## Critérios de qualidade

Um sprite só entra no projeto se:
- estiver nítido;
- tiver silhouette forte;
- usar o mesmo eixo de luz;
- estiver centralizado;
- mantiver leitura visual em tamanho pequeno;
- parecer parte do mesmo universo.

## Decisões futuras

Se o projeto evoluir, este arquivo deve ser atualizado primeiro.
Ele é a referência de contexto para:
- novos prompts;
- novos mascotes;
- ajustes na direção de arte;
- integração com o aplicativo;
- colaboração com outras IAs ou pessoas.

## Observação final

O objetivo não é produzir imagens isoladas bonitas.
O objetivo é construir uma coleção consistente, versionada e escalável.
