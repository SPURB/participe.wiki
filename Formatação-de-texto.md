# Títulos e subtítulos
Dentro de uma consulta, o título principal aparece na capa encapsulado pelas *tags* `<h1>` e `</h1>`. Os próximos níveis ficam dentro da coluna de texto e vão sendo reduzidos na medida em que o nível aumenta, e podem ser usados junto com um subtítulo de mesmo nível:

```HTML
<h2>Título da seção</h2>
<h2 class="subtitulo">Subtítulo da seção, se houver</h2>
```

| Nível | *Tag* HTML | Proporção do título | Proporção do subtítulo |
| ----- | ---------- | ------------------- | ---------------------- |
| 1     | `h2`       | 200%                | 140%                   |
| 2     | `h3`       | 160%                | 120%                   |
| 3     | `h4`       | 140%                | 100%                   |
| 4     | `h5`       | 120%                | 80%                    |
| 5     | `h6`       | 100%                | 80%                    |

Os títulos de nível 1 são espaçados do conteúdo anterior no dobro do que os de níveis maiores.

# Parágrafos
O tamanho da fonte dos textos é 20 pixels, para telas *desktop*, e 16 para dispositivos móveis e o espaçamento entre linhas é de 160% (32 e 25,6 pixels, respectivamente). O espaço entre parágrafos tem o mesmo tamanho da fonte.

# Listas simples (sem ordem)
Ficam encapsuladas dentro das *tags* `<ul>` e `</ul>` e o marcador é um quadrado da mesma cor do texto.

# Listas ordenadas
As listas ordenadas podem ser de quatro tipos (com números decimais ou romanos, letras maiúsculas ou minúsculas), aplicados quando atribui-se a respectiva classe à tag `ol`:
```HTML
<ol class="[nome da classe CSS]">
    <li>...</li>
</ol>
```
| Tipo da numeração da lista | Nome da classe CSS |
|----------------------------|--------------------|
| Números decimais (1, 2, 3...) | `decimais` |
| Número romanos (I, II, III...) | `romanos` |
| Letras minúsculas (a, b, c...) | `minusculas` |
| Letras maiúsculas (A, B, C...) | `maiúsculas` |

# Citações em bloco
São delimitadas pelas *tags* `<blockquote>` e `</blockquote>` e aparecem dentro de um *box* destacado do texto de parágrafo com um marcador de "abre aspas" antes da citação. Separa-se a citação em parágrafos encapsulados por `<p>` e `</p>`, e há a possibilidade de acrescentar a fonte da citação, aplicando a classe "fonte" à um elemento `p`:
```HTML
<blockquote>
    <p>É importante, para o reequilíbrio das dinâmicas metropolitanas, (...)</p>
    <p class="fonte">Fonte da citação</p>
</blockquote>
```

# Textos jurídicos na íntegra
Uma forma particular de se fazer uma citação em bloco é atribuir a classe CSS "leg" ao elemento `blockquote`. Isso faz com que o texto fique dentro de um *box* (menos marcado que o de citação em bloco). O texto é dividido em parágrafos e a primeira linha de cada um tem uma indentação. Também é possível destacar um *caput*, atribuindo a classe "caput" à um elemento de parágrafo `p`.
```HTML
<blockquote class="leg">
    <p class="caput">Caput do texto</p>
    <p>Primeiro parágrafo.</p>
    <p>Segundoparágrafo.</p>
    ...
</blockquote>
```