# METADATA SPEC — GX Pixel Heroes

## Exemplo de metadata.json

```json
{
  "id": "mascote_001",
  "nome": "Drako",
  "elemento": "Fogo",
  "raridade": "Epico",
  "linha_evolutiva": [
    "egg",
    "baby",
    "juvenile",
    "hero",
    "divine"
  ],
  "cor_principal": "#FF5A3A",
  "cores_secundarias": ["#7A1E12", "#FFD166"],
  "silhueta": "dragon-like",
  "personalidade": "corajoso",
  "estilo": "modern_high_detail_pixel_art",
  "canvas": "128x128",
  "fundo": "transparent",
  "proporcao": "chibi_heroic",
  "luz_principal": "upper_left",
  "outline": "dark_consistent",
  "observacoes": "sprite mestre aprovado"
}
```

## Campos recomendados

- `id`: identificador único do mascote
- `nome`: nome público
- `elemento`: fogo, água, planta, elétrico, sombra, luz etc.
- `raridade`: comum, raro, épico, lendário, divino
- `linha_evolutiva`: ordem dos estados
- `cor_principal`: cor dominante
- `cores_secundarias`: cores complementares
- `silhueta`: descrição resumida da forma
- `personalidade`: traço narrativo
- `estilo`: nome do estilo visual
- `canvas`: resolução-base
- `fundo`: geralmente `transparent`
- `proporcao`: descrição da proporção visual
- `luz_principal`: direção da luz
- `outline`: regra do contorno
- `observacoes`: observações de aprovação

## Regra

Se o metadata não ajuda a reproduzir o personagem depois, ele está incompleto.
