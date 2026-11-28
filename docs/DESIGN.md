# Sistema de Design Tucari

> A linguagem visual do Tucari — para que tudo que construímos tenha a mesma cara:
> brasileiro, humano, confiável, nunca genérico. Este é o documento de referência
> (o nosso "design system"). Derivado das páginas reais de tucari.com.br.

## Princípios

1. **Humano antes de técnico.** Respiro, calor, clareza. Nada de muro de texto.
2. **Nunca "cara de IA".** Sem gradiente roxo→azul padrão, sem tudo centralizado,
   sem `rounded-lg` em tudo, sem emoji como marcador de seção. Escolhas específicas.
3. **Honestidade visual.** Mostrar o estado real (beta, em construção) com dignidade.
4. **Brasil na identidade.** O tucano (Tuka), a natureza, o laranja do pôr do sol.
5. **Acessível.** Contraste legível, foco visível, funciona no celular.

## Cores (tokens canônicos)

| Token | Hex | Uso |
|---|---|---|
| `--ink` | `#0C1728` | Fundo escuro principal, texto forte (midnight) |
| `--ink-2` | `#121F33` | Segundo tom escuro (gradientes) |
| `--orange` | `#F47A20` | **Cor de marca** — CTAs, destaques, links |
| `--amber` | `#F89B3C` | Secundária / início do gradiente |
| `--sky` | `#79CBEA` | Apoio (céu, detalhes) |
| `--porcelain` | `#F5F3ED` | Fundo claro **quente** (preferir a branco frio) |
| `--paper-2` | `#EEF2F7` | Fundo claro alternativo (seções) |
| `--green` | `#22C55E` | Sucesso / "funciona" |
| `--line` | `#E4E0D6` | Bordas sutis |
| `--t-ink` | `#0C1728` | Texto primário |
| `--t-muted` | `#56616F` | Texto secundário |

**Gradiente de marca:** `linear-gradient(135deg, #F89B3C, #F47A20)` — botões e destaques.
**Neutro escolhido:** porcelana quente (#F5F3ED), não cinza puro — tem alma.

## Tipografia

| Papel | Fonte | Quando |
|---|---|---|
| Display | **Poppins** (700/800) | Títulos, marca, botões |
| Corpo | **Inter** | Texto de interface e parágrafos |
| Mono | **JetBrains Mono** | Rótulos (eyebrows), dados, código |
| Editorial | **Georgia** (serif) | Páginas de alma: Filosofia, manifestos |

- Eyebrow: mono, 11–12px, `letter-spacing:.2em`, MAIÚSCULAS, cor laranja.
- Títulos: `text-wrap:balance`, `letter-spacing:-.5px`, peso 800.
- Corpo: ~65 caracteres de largura, `line-height` 1.6–1.8.

## Forma e profundidade

- **Raios:** botões/cards 12–16px; cards grandes 20–24px; pílulas 999px.
- **Sombra suave:** `0 18px 40px -28px rgba(12,23,40,.4)` (nunca sombra dura).
- **Brilho de marca:** halo radial laranja atrás de heróis (`radial-gradient`).

## Componentes

**Botão primário**
```
background:linear-gradient(135deg,#F89B3C,#F47A20); color:#3a2200;
font:700 15px "Poppins"; border:0; border-radius:13px; padding:14px 22px;
box-shadow:0 12px 26px -10px rgba(244,122,32,.65);
```
**Pílula / tag**
```
font:700 11px "JetBrains Mono"; letter-spacing:.14em; text-transform:uppercase;
color:#F47A20; background:rgba(244,122,32,.1); padding:5px 13px; border-radius:999px;
```
**Card**
```
background:#fff; border:1px solid #E7E2D7; border-radius:18px; padding:24px;
box-shadow:0 18px 40px -28px rgba(12,23,40,.4);
```
**Hero escuro:** fundo `linear-gradient(165deg,#0C1728,#15263f)`, halo laranja, Tuka.

## Movimento (sutil, nunca exagerado)

- Transições 180–300ms, `ease`. Hover sobe 2px (`translateY(-2px)`).
- Entradas com leve fade + translateY. Respeitar `prefers-reduced-motion`.
- Menos é mais: um momento orquestrado vale mais que efeitos espalhados.

## Mascote

**Tuka**, o tucano. Poses disponíveis (em /assets): `tuka-vigia`, `tuka-galho`,
`tuka-voando`, `tuka-pensativo`, `tuka-emblema`. Usar com drop-shadow suave.
Guatá (capivara) = marca anterior; aparece só na narrativa "passou o bastão".

## O que evitar

- Branco/cinza frio como fundo padrão → usar porcelana quente.
- Roxo-gradiente, Space Grotesk/Inter como "fonte segura" genérica, tudo centralizado.
- Emoji como ícone de UI → preferir **SVG** limpo (traço 1.9, cor laranja).

## O sistema (plataformas) — uma marca, várias mãos

A **marca e os princípios** (cores, fontes, Tuka, "jeito Tucari") são os mesmos em
todo lugar. O que muda é **onde** cada token é aplicado:

| Plataforma | Como aplica os tokens |
|---|---|
| **Site e apps web** | `tucari-tokens.css` direto (`var(--orange)` etc.). |
| **Tucari Game (console)** | A UI é HTML/CSS — importa o `tucari-tokens.css`. O design system É a base dela. |
| **Tucari OS Desktop** | Tema GTK/Qt, Plymouth (boot), greeter (login), ícones, wallpapers — **mesmas cores/fontes/Tuka**, traduzidas pro formato de cada tema. |
| **Tucari Server** | Pacote `tucari-visual` (os-release, menu, logo) — alinhar aos mesmos tokens. |

### Regras de ouro ao levar pro sistema
- **Cor de marca** em botões/foco/seleção = `#F47A20`. Fundos escuros = `#0C1728`.
- **Boot/login nunca improvisados**: Plymouth e greeter seguem a paleta; nada de
  papel de parede de base de terceiros (ex.: trocar o padrão da Bazzite no Game).
- **Tuka com função**, não enfeite: guia, boas-vindas, estados vazios.
- **Acessível**: contraste legível, foco visível, funciona no controle (console).

> Fonte única da verdade: este documento. Site, OS, Game e apps bebem daqui.
