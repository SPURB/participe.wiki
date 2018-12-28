O componente `Imagem.vue` permite que imagens sejam inseridas no conteúdo de uma consulta. É necessário importá-lo e escrever um objeto _json_ com as informações da imagem (URL, legenda, título, _caption_...), que pode ser renderizada de seis maneiras diferentes: _default_, na coluna, em destaque, tipo _hero_, como mapa com legenda e gerada a partir do _plugin_ [ai2html](http://ai2html.org/). Cada forma define um objeto _json_ mínimo diferente.

```Vue
<script>
import Imagem from '@/components/Imagem'

export default {
    data () {
        return {
            nome_do_objeto_json: { ... }
        }
    }
    components: {
        Imagem
    }
}
</script>
```

```Vue
<Imagem :dados="nome_do_objeto_json"></Imagem>
```

# _Default_
Essa forma renderiza a imagem em suas dimensões originais (com restrição de largura igual à da coluna).

```JS
objeto: {
    tipo: 'default',
    url: 'https://placehold.it/400x300',
    caption: 'Legenda que aparecerá abaixo da imagem',
    fonte: 'Fonte da imagem'
}
```
```Vue
<Imagem :dados="objeto"></Imagem>
```

![Imagem tipo 'default'](https://github.com/SPURB/wiki-assets/blob/master/participe/default.jpg)

# Coluna
Força a imagem a ter a mesma largura da coluna.

```JS
objeto: {
    tipo: 'coluna',
    url: 'https://placehold.it/400x300',
    caption: 'Legenda que aparecerá abaixo da imagem',
    fonte: 'Fonte da imagem'
}
```
```Vue
<Imagem :dados="objeto"></Imagem>
```

![Imagem em coluna](https://github.com/SPURB/wiki-assets/blob/master/participe/coluna.jpg)

# Destaque
Exibe a imagem em seu tamanho original (dimensões limitadas às da tela) numa caixa escura com as dimensões da tela.

```JS
objeto: {
    tipo: 'destaque',
    url: 'https://placehold.it/1200x800',
    caption: 'Legenda que aparecerá abaixo da imagem',
    fonte: 'Fonte da imagem'
}
```
```Vue
<Imagem :dados="objeto"></Imagem>
```

![Imagem em destaque](https://github.com/SPURB/wiki-assets/blob/master/participe/destaque.jpg)

# _Hero_
Em dispositivos _desktop_, força as dimensões da imagem às da tela. Em dispositivos _mobile_ (sentido "retrato"), é renderizada num fundo escuro com as dimensões da tela.

```JS
objeto: {
    tipo: 'hero',
    url: 'https://placehold.it/1600x900',
    caption: 'Legenda que aparecerá abaixo da imagem',
    fonte: 'Fonte da imagem'
}
```
```Vue
<Imagem :dados="objeto"></Imagem>
```

![Hero](https://github.com/SPURB/wiki-assets/blob/master/participe/hero.jpg)

# Mapa
Gera uma caixa que contém a imagem do mapa, título, legenda e fonte. Cada objeto dentro da _array_ `legenda` é um objeto que contém as seguintes propriedades:
* `simbolo`: vazio (`''`) ou com o endereço de uma imagem usada no mapa (como ícones ou texturas de áreas)
* `linha`: _boolean_ que informa se a legenda se trata de um elemento em linha ou não
* `fundo`: define uma cor de fundo para o elemento de legenda
* `descricao`: a definição do que o elemento representa no mapa

```JS
objeto: {
    tipo: 'mapa',
    url: 'https://placehold.it/1600x900',
    titulo: 'Título do mapa',
    legenda: [
        { simbolo: 'https://participe.gestaourbana.prefeitura.sp.gov.br/arquivos/piu-anhembi/img/legendaHabitacao1.gif', linha: false, fundo: '', descricao: 'Legenda de imagem' },
        { simbolo: '', linha: false, fundo: 'blue', descricao: 'Legenda de área' },
        { simbolo: '', linha: true, fundo: 'red', descricao: 'Legenda de linha' }
    ],
    fonte: 'Fonte da imagem'
}
```
```Vue
<Imagem :dados="objeto"></Imagem>
```

![Mapa](https://github.com/SPURB/wiki-assets/blob/master/participe/mapa.jpg)