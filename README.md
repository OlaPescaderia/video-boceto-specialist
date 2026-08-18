# video-boceto-specialist

Repo de trabajo para armar, con Claude Code, el boceto técnico de cada video antes de
un rodaje real — pasando primero por una maqueta/previz generada en Higgsfield.

## Cómo usarlo

1. Abrí este repo con Claude Code. `CLAUDE.md` le da todo el contexto y el método.
2. Arrancá un boceto nuevo pidiéndole a Claude Code: "arranquemos el boceto de [video]".
   Va a pedirte el brief rápido (canción, referencia, duración, locación, equipo).
3. Iteren la maqueta en Higgsfield plano por plano (técnica de bloques).
4. Cuando la maqueta esté aprobada, pedile que la convierta en el boceto final
   (`templates/boceto-template.md`) y en la shot list operativa
   (`templates/shot-list-template.md`).
5. Cada video nuevo vive en su propia carpeta: `bocetos/AAAA-MM-DD-nombre-corto/`.

## Estructura

```
video-boceto-specialist/
├── CLAUDE.md                     # contexto y método para Claude Code
├── README.md
├── bocetos/                      # un boceto final por video (se va llenando)
├── templates/
│   ├── boceto-template.md        # documento completo plano por plano
│   └── shot-list-template.md     # versión operativa para llevar al set
└── referencias/
    ├── tecnica-bloques.md        # cómo escribir prompts de maqueta
    ├── maqueta-higgsfield.md     # flujo de previz en Higgsfield
    └── colaboradores.md          # equipo habitual y roles
```
