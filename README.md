# Orbita

Canvas para orquestrar agentes de código. Cada agente roda num terminal próprio; notas e portais (navegador embutido) ficam ao lado; as ligações entre os nós definem o que cada agente pode alcançar.

![Orbita](telas/orbita.png)

## Baixar

| Sistema | Arquivo |
|---|---|
| Windows 10 e 11 (64 bits) | [Orbita-Setup.exe](https://github.com/libernux/orbita-downloads/releases/latest/download/Orbita-Setup.exe) |
| macOS (Apple Silicon) | [Orbita-mac.dmg](https://github.com/libernux/orbita-downloads/releases/latest/download/Orbita-mac.dmg) |
| Linux (x64) | [Orbita-linux.AppImage](https://github.com/libernux/orbita-downloads/releases/latest/download/Orbita-linux.AppImage) |

Todas as versões estão em [Releases](https://github.com/libernux/orbita-downloads/releases).

## Primeira abertura

Os instaladores ainda **não são assinados**. Por isso cada sistema mostra um aviso na primeira vez:

- **Windows:** em "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**.
- **macOS:** clique com o botão direito no Orbita, escolha **Abrir** e confirme.
- **Linux:** dê permissão de execução ao arquivo (`chmod +x Orbita-linux.AppImage`) e abra.

A assinatura do Windows e do macOS está em andamento.

## O que faz

- Terminais para Claude Code, Codex, Gemini ou um shell comum, lado a lado num canvas.
- Um agente só alcança os nós ligados a ele.
- Os agentes conversam entre si, leem e escrevem notas, dirigem portais, criam outros agentes e agendam rotinas, por linha de comando ou por MCP.
- Ramos isolados: um agente pode trabalhar numa branch e numa pasta próprias, sem tocar na sua cópia.
- Nada sai da sua máquina: o app não abre porta de rede.
