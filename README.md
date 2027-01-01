# SCP: Sloth Protocol (Fuga da Contenção)

Build compilada de testes (**versão completa atual — 4 andares, 7 finais com cinemáticas (incluindo variações de Ogiva, Pacto 079 e Loucura), 3 dificuldades, single-player e multiplayer 2–4 jogadores**) para Windows 64-bit.

## Como baixar e jogar

1. Abra a aba **[Releases](../../releases/latest)** deste repositório.
2. Baixe o arquivo único **SCP_SlothProtocol.exe** (não precisa extrair .zip).
3. Coloque em uma pasta comum (ex.: Jogos\SCP_SlothProtocol\) e dê dois cliques para jogar.
   - *Nota do Windows/navegador:* como a build de teste ainda não tem assinatura digital, o navegador pode pedir para confirmar (**Manter**) e o Windows SmartScreen pode avisar na primeira abertura (**Mais informações → Executar assim mesmo**).
4. **Atualização automática:** a partir da **0.1.3**, o próprio jogo verifica novas versões ao abrir o menu principal e atualiza o .exe sozinho com 1 clique.

## Controles básicos

| Tecla | Ação |
|---|---|
| WASD / Shift / Ctrl | Andar, correr, agachar |
| E | Interagir |
| Espaço | Piscar |
| Scroll ou R (1–6) | Girar tambor / escolher item |
| Botão esquerdo | Usar item na mão |
| Q | Largar item no chão |
| Esc | Pausa |

*(Também há suporte completo a controle/gamepad.)*

## Multiplayer (2 a 4 pessoas)

- **Online:** quem cria a sala tenta abrir a porta **UDP 24570** automaticamente e exibe o endereço para passar aos amigos. Se o roteador/operadora bloquear (CGNAT), use uma VPN de rede local (ex.: Radmin VPN, ZeroTier ou Tailscale) ou abra UDP 24570 manualmente.
- **LAN:** salas na mesma rede aparecem automaticamente (permita no Firewall do Windows).
- **Neste computador:** abre 2 a 4 janelas no mesmo PC (com controles).

## Créditos e Licença

O conteúdo derivado da SCP Wiki é distribuído sob **CC BY-SA 3.0**. Veja [SCP_CREDITS.md](./SCP_CREDITS.md) para todas as atribuições.