
#  Nativewind | Tailwind 

## Introdução

- O **Nativewindow** eh uma biblioteca que compila a sintaxe de estilização do Tailwind para o formato compatível com o **React Native** ( Style Sheets )

- Tendo em vista que nesse projeto ele será a principal maneira de estilização dos componentes, será anexado abaixo o passo a passo para instalar ele, assim como também um guia básico da sintaxe dele

## Instalação

 1) Será preciso instalar o Nativewindow assim como suas dependências

 ```
npm install nativewind react-native-reanimated@~3.17.4 react-native-safe-area-context@5.4.0
npm install --dev tailwindcss@^3.4.17 prettier-plugin-tailwindcss@^0.5.11
 ```

 2) Configurar o Tailwind CSS

 - Primeiramente, é necessário rodar o comando abaixo afim de criar o arquivo de configuração do tailwind **tailwind.config.js**
 ```
 npx tailwindcss init
 ```

- Logo após, é necessário configurar esse mesmo arquivo ( tailwind.config.js )

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  // NOTE: incluir aqui todos os caminhos de todos os arquivos que possuem classes do Nativewindow sendo usadas
  content: ["./App.tsx", "./components/**/*.{js,jsx,ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: {
    extend: {},
  },
  plugins: [],
}
```
 
 - Criar um arquivo CSS **( global.css ) **para adicionar as diretivas do tailwind

 ```
 @tailwind base;
@tailwind components;
@tailwind utilities;
 ```

3) Adicionar as configurações do Babel **( babel.config.js )**

```
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ["babel-preset-expo", { jsxImportSource: "nativewind" }],
      "nativewind/babel",
    ],
  };
};
```

4) Criar ou modificar o **metro.config.js**

- Criar um arquivo chamado **metro.config.js** no diretório raiz do projeto e adicionar as seguintes configurações

```
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require('nativewind/metro');
 
const config = getDefaultConfig(__dirname)
 
module.exports = withNativeWind(config, { input: './global.css' })
```

5) Importar o arquivo global CSS criado acima no componente raiz **( App.js )**

```
import "./global.css"
 
export default App() {
  /* Your App */
}
```

6) Modificar as configurações do json ** ( app.json )**

```
{
  "expo": {
    "web": {
      "bundler": "metro"
    }
  }
}
```

**Com isso o Nativewindow estará funcionando no seu projeto**

## Sintaxe

### Classes mais usadas

#### Layout e Espaçamento

```javascript
<View className="flex-1 justify-center items-center p-4 gap-2">
  <Text className="mb-4">Exemplo</Text>
</View>

```

- **flex-1**: ocupa todo o espaço disponível

- **justify-center**: centralizar verticalmente

- **items-center**: centraliza horizontalmente

- **p-4, m-2**: padding e margin

- **gap-2**: espaçamento entre filhos

### Tipografia

```javascript
<Text className="text-xl font-bold text-gray-700">
  Olá
</Text>

```

- **bg-***: cor de fundo (bg-blue-500)

- **border, border-2**: largura da borda

- **border-red-500**: cor da borda

- **rounded, rounded-lg, rounded-full**: cantos arredondados


### Tamanhos


```javascript 
<View className="w-32 h-32 bg-purple-300 rounded-lg" />

```

- **w-***: largura (w-16, w-1/2, w-full)

- **h-***: altura (h-10, h-screen)

- Para adicionar valores personalizados basta colocar **w-[XX px || vh || vw || %]**

### Shadow 

```javascript
<View className="bg-white shadow-md rounded-lg p-4">
  <Text>Sombra suave</Text>
</View>

```

