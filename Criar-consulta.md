# Criar consulta
Instruções para criar uma consulta.

## Altere
Para criar uma consulta é necessário alterar os arquivos:

* *vue.config.js*
```javascript
pluginOptions: {
	prerenderSpa: {
		renderRoutes: [
			'/minha-consulta-publica'
```

* *src/router.js*
```javascript
export default new Router({
	routes: [
		{
			path: '/minha-consulta-publica',
			name: 'MinhaConsultaPublica',
			component: () => import(/* webpackChunkName: "MinhaConsultaPublica" */ '@/views/MinhaConsultaPublica'),
			meta: {
				id: 999
			}
		}
```

## Crie 

Crie um arquivo, neste exemplo:
``` 
src/views/MinhaConsultaPublica.vue
```

Para criá-lo duplique o arquivo `src/view/__TEMPLATE_NOVAS_CONSULTAS__.vue` salvando-o com o nome da sua consulta no padrão __PascalCase__ conforme especificado no exemplo.

Rode o comando `npm run serve`.

A sua consulta está disponível em http://localhost:8080/minha-consulta-publica. 

## Publicar
Veja como [criar uma url de homologação](https://github.com/SPURB/participe/wiki/Homologacao-com-pull-request).