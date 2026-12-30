# SCP: Sloth Protocol (Fuga da Contenção)

Build compilada de testes (**versão completa atual — 3 andares, 6 finais, single-player e multiplayer 2–4 jogadores**) para Windows 64-bit.

## Como baixar e jogar

1. Abra a aba **[Releases](../../releases/latest)** deste repositório.
2. Baixe o arquivo SCP_SlothProtocol-v0.1.0-win64.zip.
3. **Extraia todo o conteúdo do .zip** para uma pasta no seu PC (não rode direto de dentro do .zip).
4. Execute **SCP_SlothProtocol.exe** (mantenha SCP_SlothProtocol.pck na mesma pasta).
   - *Nota do Windows:* como a build de teste ainda não tem assinatura digital, o Windows SmartScreen pode avisar na primeira abertura. Clique em **Mais informações → Executar assim mesmo**.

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