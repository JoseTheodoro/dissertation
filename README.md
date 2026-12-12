# Dissertation

![Capítulo de exemplo no modo Paper](validation/screenshots/t04-paper-introduction.png)

Tema monocromático para escrever textos longos no Obsidian. Só CSS: sem plugins, build ou recursos remotos. Tem dois modos, Paper (claro) e Graphite (escuro).

Estado: [versão 1.0.0](https://github.com/JoseTheodoro/dissertation/releases/tag/1.0.0), testada em um único ambiente (veja [Compatibilidade](#compatibilidade)).

## Instalação

1. Na pasta do vault, crie `.obsidian/themes/Dissertation/`.
2. Copie `manifest.json` e `theme.css` para essa pasta.
3. Em **Settings → Appearance → Themes**, selecione **Dissertation**. Se ele não aparecer, reinicie o Obsidian.

Para atualizar, copie os dois arquivos de novo.

### Começar com o vault inicial

O vault é opcional. Ele traz página de título, resumo, sumário, sete capítulos, apêndice, referências e quatro modelos.

1. Copie `example-vault/` para outro lugar e abra a cópia como vault.
2. Instale o tema nela, como acima.
3. Abra a nota `README`, que explica como criar um capítulo.

Se já tem um vault, copie só a pasta `Templates`.

### Desinstalar

Volte ao tema Default e apague a pasta `Dissertation`. As notas não mudam.

## Ajustes recomendados

- **Font size: 17.** O Obsidian controla esse valor e guarda o ajuste em cada dispositivo, então o tema não o define.
- **Show inline title: desligado**, se o nome do arquivo repetir o título da nota.
- **Editor → Properties in document: Hidden**, se não quiser ver `cssclasses` no topo dos capítulos.

Um acento escolhido em **Accent color** substitui o cinza do tema.

## Escrever um capítulo

Comece a nota assim:

```markdown
---
cssclasses:
  - dissertation-chapter
---

> [!chapter-number] 02

# Theoretical Foundations

## 2.1 Formal Systems
```

O numeral é texto seu: aceita `1`, `100`, `IV` ou `A`, e nada é numerado automaticamente. Para editá-lo no Live Preview, clique nele. Sem numeral, apague a linha inteira do callout; se só o número faltar, o Obsidian mostra "Chapter number".

### Classes de nota

| Classe | Efeito |
|---|---|
| `dissertation-chapter` | Numeral grande à direita e título com uma linha abaixo |
| `dissertation-appendix` | Título como o de capítulo. Para usar também o numeral, inclua `dissertation-chapter` |
| `dissertation-part` | Título maior e mais espaçado |
| `dissertation-cover` | Página de título centralizada |
| `dissertation-abstract` | Título discreto |
| `dissertation-acknowledgments` | Prosa normal |
| `dissertation-dedication` | Texto centralizado |
| `dissertation-bibliography` | Entradas compactas, com recuo na segunda linha em Reading View |
| `dissertation-paper` | Artigo: título centralizado, autores, resumo e seções menores |
| `dissertation-wide` | Usa a largura toda do painel. Combina com as outras |

Notas sem essas classes continuam comuns. Há um exemplo de cada classe em `example-vault/`.

### Blocos científicos

```markdown
> [!theorem] Theorem 2.1 — Composition
> The composition of two total functions is total.

> [!proof] Proof
> For each $a \in A$, both $f(a)$ and $g(f(a))$ are defined.
>
> $\square$
```

| Identificadores | Aparência |
|---|---|
| `definition`, `axiom`, `theorem`, `lemma`, `proposition`, `corollary`, `conjecture` | Linha lateral clara |
| `hypothesis`, `research-question`, `limitation`, `contribution` | Linha lateral mais escura |
| `proof` | Texto simples com rótulo em negrito |
| `example`, `remark`, `algorithm` | Fundo suave |
| `caption` | Legenda pequena, escrita logo abaixo da tabela ou figura |
| `authors`, `abstract` | Só em artigos: autores centralizados, com a instituição no corpo do bloco, e resumo com recuo |

Para fechar uma prova, digite `$\square$` depois da última palavra, e o tema o alinha à direita. Se ela termina numa equação em bloco, use `\tag*{$\square$}` dentro da equação.

Escreva o título e o número de cada bloco. Os outros callouts do Obsidian mantêm cor e ícone.

Equações em bloco (`$$`) e tabelas largas rolam dentro do próprio espaço. Fórmulas longas no meio do texto (`$`) quebram de linha nos operadores. Frações largas, raízes e parênteses grandes (`\left( … \right)`) não quebram e podem fazer a nota rolar para o lado, então use `$$` nesses casos.

Para satisfação lógica, prefira `\vDash` e `\nvDash`. No Obsidian 1.15.1, `\models` sai pequeno e `\not\models` desloca o traço da negação, em qualquer tema.

`04 - Research Notes/Scientific Stress Test.md`, no vault de exemplo, mostra tudo isso junto.

### Citar e referenciar

Dê um identificador ao que quer citar e crie um link para ele. Ao passar o mouse, o Obsidian mostra o teorema, a equação ou a fonte sem sair da frase. No Live Preview, segure `Cmd` (`Ctrl` no Windows e no Linux). Isso é nativo e depende do plugin **Page preview** ligado.

| Para | No alvo | No texto |
|---|---|---|
| Teorema, algoritmo ou tabela | `^thm-1` em linha própria depois do bloco, com uma linha vazia antes e outra depois | `[Theorem 1](#^thm-1)` |
| Equação | `\tag{1}` dentro dela e `^eq-1` depois, da mesma forma | `[(1)](#^eq-1)` |
| Figura | `^fig-1` no fim da linha da imagem | `[Figure 1](#^fig-1)` |
| Fonte, por autor | `^author-a` no fim da entrada em `References` | `([Author A, Year](References.md#^author-a))` |
| Fonte, por número | O mesmo | `\[[1](References.md#^author-a), [2](References.md#^author-b)\]` |

- Ajuste o caminho até `References.md` conforme a pasta da nota.
- Nas citações por número, mantenha as barras antes dos colchetes externos. Sem elas, o link quebra no Live Preview.
- Os identificadores aparecem no Live Preview e somem no Reading View.
- Os números são texto seu. Se renumerar um teorema, corrija também os links.

Para algoritmos com matemática, use uma lista numerada dentro de `algorithm`, porque blocos de código não mostram fórmulas. A numeração recomeça em cada nível.

`04 - Research Notes/Layout Fixtures/Paper.md` tem exemplos prontos para copiar.

### Escrever com foco

1. Deixe **Settings → Editor → Readable line length** ligado.
2. Recolha as barras laterais com os botões nos cantos superiores da janela, ou pelos comandos **Toggle left sidebar** e **Toggle right sidebar**.
3. Se quiser, desligue **Settings → Appearance → Show ribbon** e use a tela cheia do sistema.

## Fontes

O tema funciona sem instalar nada. Para o visual pretendido, instale as fontes no sistema e reinicie o Obsidian. A Source Sans 3 é a que mais importa:

- Texto: [Source Sans 3](https://github.com/adobe-fonts/source-sans/releases)
- Interface: [Inter](https://rsms.me/inter/), que já vem com o Obsidian 1.15.1
- Código: [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

Para conferir a fonte em uso, abra o DevTools (`Cmd+Option+I` no macOS, `Ctrl+Shift+I` no Windows e no Linux), inspecione um parágrafo e veja **Computed → Rendered Fonts**. Uma fonte escolhida em **Appearance → Text font** tem prioridade sobre a do tema.

## Compatibilidade

Testado somente no Obsidian 1.15.1 em macOS 27.2.1. Por isso o `minAppVersion` é 1.15.1; versões anteriores não foram testadas. Windows, Linux e celular também não. Os resultados estão em [validation/results.md](validation/results.md).

## Licença

[MIT](LICENSE), © 2026 Theodoro. As fontes não estão incluídas e têm licenças próprias.
