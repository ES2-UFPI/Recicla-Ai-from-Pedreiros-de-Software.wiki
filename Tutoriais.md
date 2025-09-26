# Tutoriais das Tecnologias Utilizadas

<details>

<summary> React Native + Expo + Typescript || Exemplo de Hello World </summary>

Criando um App "Hello World" com React Native + Expo + TypeScript

## Vídeo
----- editar o link\
[Tutorial em Video](https://drive.google.com/file/d/1Ei6RQUs1LoBEB1BkjPrlZjemdbAXcOBZ/view?usp=sharing) 

## Pré-requisitos
Antes de começar, você precisa ter instalado:

- Node.js (recomendado LTS) → [Download aqui](https://nodejs.org/pt)

- npm (vem junto com o Node.js) ou yarn

- Expo Go App no celular (Android/iOS), disponível na Google Play Store/App Store

- Git (se quiser versionar seu projeto)

## Passo 1: Criar um novo projeto Expo com TypeScript
No terminal, execute:
```bash
  npx create-expo-app meu-app -t blank-typescript
```
Isso cria um projeto chamado `meu-app` já configurado com TypeScript.

## Passo 2: Entrar no projeto e rodar
```bash
  cd meu-app
  npx expo start
```
Agora você pode:

 - Escanear o QR Code gerado no terminal com o Expo Go no celular 📱
 - Rodar no emulador Android/iOS (se tiver configurado)
## Passo 3: Estrutura inicial do projeto
Depois de criado, seu projeto terá essa estrutura:
```bash
  meu-app/
  │── App.tsx        # Arquivo principal
  │── tsconfig.json  # Configurações TypeScript
  │── package.json   # Dependências e scripts
  └── node_modules/

```
## Passo 4: Criar um Hello World
Abra o arquivo `App.tsx` e substitua pelo seguinte código ou apenas substitua o conteúdo do componente `Text` para Hello World:

```typescript
import { StatusBar } from "expo-status-bar";
import { StyleSheet, Text, View } from "react-native";

export default function App() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>👋 Hello World com React Native + Expo + TypeScript!</Text>
      <StatusBar style="auto" />
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
  },
  title: {
    fontSize: 20,
    fontWeight: "bold",
    color: "#1e40af",
    textAlign: "center",
    paddingHorizontal: 20,
  },
});

```
```typescript
<Text>Hello World</Text>
```
## Resultado esperado
Ao rodar o app, você verá uma tela com o texto:
```bash
  👋 Hello World com React Native + Expo + TypeScript!
```
[![hello-world.jpg](https://i.postimg.cc/PqpYFbtC/hello-world.jpg)](https://postimg.cc/gwpxxZLp)
</details>

<details>

<summary> Exemplo de Persistência </summary>

Para salvar nossos dados iremos utilizar o Supabase, tanto para Auth como para Banco de dados (no fundo é Postgres).

## Vídeo

[Tutorial em Video](https://drive.google.com/file/d/1Ei6RQUs1LoBEB1BkjPrlZjemdbAXcOBZ/view?usp=sharing)

## Configuraçao Inicial

- Adicionar dependências do Supabase ao nosso projeto.

  ```bash
  npx expo install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill
  ```

- Criar novo projeto no Supabase e aguardar configuraçao inicial ([Supabase Dashboard](https://supabase.com/dashboard)).
- Salve as variaveis importantes para a configuraçao: `AnonKey`, `supabaseUrl`
- Pra esse tutorial, va na aba `SQL Editor` e use o `User Management Starter` no quickstart.
- Crie um arquivo de configuraçao `supabase.ts` e adicione o seguinte codigo:

  ```typescript
  import AsyncStorage from '@react-native-async-storage/async-storage';
  import { createClient } from '@supabase/supabase-js';
  import 'react-native-url-polyfill/auto';

  const supabaseUrl = EXPO_PUBLIC_URL;
  const supabaseAnonKey = EXPO_PUBLIC_API_KEY;

  export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
    auth: {
        storage: AsyncStorage,
        autoRefreshToken: true,
        persistSession: true,
        detectSessionInUrl: false,
    },
  });
  ```

- Adicione um arquivo para fazermos a autenticaçao.

```typescript
import { Button, Input } from '@rneui/themed'
import React, { useState } from 'react'
import { Alert, AppState, StyleSheet, View } from 'react-native'
import { supabase } from '../utils/supabase'

AppState.addEventListener('change', (state) => {
if (state === 'active') {
    supabase.auth.startAutoRefresh()
} else {
    supabase.auth.stopAutoRefresh()
}
})

export default function Auth() {
const [email, setEmail] = useState('')
const [password, setPassword] = useState('')
const [loading, setLoading] = useState(false)

async function signInWithEmail() {
    setLoading(true)
    const { error } = await supabase.auth.signInWithPassword({
    email: email,
    password: password,
    })

    if (error) Alert.alert(error.message)
    setLoading(false)
}

async function signUpWithEmail() {
    setLoading(true)
    const {
    data: { session },
    error,
    } = await supabase.auth.signUp({
    email: email,
    password: password,
    })

    if (error) Alert.alert(error.message)
    setLoading(false)
}

return (
    <View style={styles.container}>
    <View style={[styles.verticallySpaced, styles.mt20]}>
        <Input
        label="Email"
        leftIcon={{ type: 'font-awesome', name: 'envelope' }}
        onChangeText={(text) => setEmail(text)}
        value={email}
        placeholder="email@endereco.com"
        autoCapitalize={'none'}
        />
    </View>
    <View style={styles.verticallySpaced}>
        <Input
        label="Password"
        leftIcon={{ type: 'font-awesome', name: 'lock' }}
        onChangeText={(text) => setPassword(text)}
        value={password}
        secureTextEntry={true}
        placeholder="Senha"
        autoCapitalize={'none'}
        />
    </View>
    <View style={[styles.verticallySpaced, styles.mt20]}>
        <Button title="Login" disabled={loading} onPress={() => signInWithEmail()} />
    </View>
    <View style={styles.verticallySpaced}>
        <Button title="Cadastrar" disabled={loading} onPress={() => signUpWithEmail()} />
    </View>
    </View>
)
}

const styles = StyleSheet.create({
container: {
    marginTop: 40,
    padding: 12,
},
verticallySpaced: {
    paddingTop: 4,
    paddingBottom: 4,
    alignSelf: 'stretch',
},
mt20: {
    marginTop: 20,
},
})  
```

- Adicione um para verificar que o login foi concluido.

```typescript
import { Button } from '@rneui/themed'
import { Session } from '@supabase/supabase-js'
import { useEffect, useState } from 'react'
import { Alert, StyleSheet, Text, View } from 'react-native'
import { supabase } from '../utils/supabase'

export default function Account({ session }: { session: Session }) {
  const [loading, setLoading] = useState(true)


  useEffect(() => {
    if (session) getProfile()
  }, [session])

  async function getProfile() {
    try {
      setLoading(true)
      if (!session?.user) throw new Error('No user on the session!')

      const { data, error, status } = await supabase
        .from('profiles')
        .select(`username, website, avatar_url`)
        .eq('id', session?.user.id)
        .single()
      if (error && status !== 406) {
        throw error
      }


    } catch (error) {
      if (error instanceof Error) {
        Alert.alert(error.message)
      }
    } finally {
      setLoading(false)
    }
  }

  async function updateProfile({
    username,
    website,
    avatar_url,
  }: {
    username: string
    website: string
    avatar_url: string
  }) {
    try {
      setLoading(true)
      if (!session?.user) throw new Error('No user on the session!')

      const updates = {
        id: session?.user.id,
        username,
        website,
        avatar_url,
        updated_at: new Date(),
      }

      const { error } = await supabase.from('profiles').upsert(updates)

      if (error) {
        throw error
      }
    } catch (error) {
      if (error instanceof Error) {
        Alert.alert(error.message)
      }
    } finally {
      setLoading(false)
    }
  }

  return (
    <View style={styles.container}>
      <View style={[styles.verticallySpaced, styles.mt20]}>
        <Text> {session?.user?.email} </Text>
      </View>

      <View style={styles.verticallySpaced}>
        <Button title="Sign Out" onPress={() => supabase.auth.signOut()} />
      </View>
    </View>
  )
}

const styles = StyleSheet.create({
  container: {
    marginTop: 40,
    padding: 12,
  },
  verticallySpaced: {
    paddingTop: 4,
    paddingBottom: 4,
    alignSelf: 'stretch',
  },
  mt20: {
    marginTop: 20,
  },
})
```

- E por ultimo criamos nosso arquivo principal.

```typescript
import Account from '@/components/Account'
import Auth from '@/components/Auth'
import AsyncStorage from '@react-native-async-storage/async-storage'
import { Session } from '@supabase/supabase-js'
import { useEffect, useState } from 'react'
import { View } from 'react-native'
import { supabase } from '../utils/supabase'

export default function App() {
  const [session, setSession] = useState<Session | null>(null)
  useEffect(() => {
    const resetSession = async () => {
      await supabase.auth.signOut();
      await AsyncStorage.clear();
      console.log("Sessão limpa!");
    };

    resetSession();
  }, []);

  useEffect(() => {
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session)
    })

    supabase.auth.onAuthStateChange((_event, session) => {
      setSession(session)
    })
  }, [])

  return (
    <View>
      {session && session.user ? <Account key={session.user.id} session={session} /> : <Auth />}      
    </View>
  )
}
```

</details>

<details>
<summary>Nativewind | Tailwind CSS</summary>

## Introdução
- O **Nativewind** é uma biblioteca que compila a sintaxe de estilização do Tailwind para o formato compatível com o **React Native** ( Style Sheets )
- Tendo em vista que nesse projeto ele será a principal maneira de estilização dos componentes, será anexado abaixo o passo a passo para instalar ele, assim como também um guia básico da sintaxe dele

[Tutorial em Video](https://youtu.be/oH6GAXLZD6E)

## Instalação
 1) Será preciso instalar o Nativewind assim como suas dependências
 ```bash
npm install nativewind react-native-reanimated@~3.17.4 react-native-safe-area-context@5.4.0
npm install --dev tailwindcss@^3.4.17 prettier-plugin-tailwindcss@^0.5.11
 ```
 
 2) Configurar o Tailwind CSS
 - Primeiramente, é necessário rodar o comando abaixo afim de criar o arquivo de configuração do tailwind **tailwind.config.js**
 ```bash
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
 ```css
 @tailwind base;
@tailwind components;
@tailwind utilities;
 ```

3) Adicionar as configurações do Babel **( babel.config.js )**
```javascript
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
```javascript
const { getDefaultConfig } = require("expo/metro-config");
const { withNativeWind } = require('nativewind/metro');
 
const config = getDefaultConfig(__dirname)
 
module.exports = withNativeWind(config, { input: './global.css' })
```

5) Importar o arquivo global CSS criado acima no componente raiz **( App.js )**
```javascript
import "./global.css"
 
export default App() {
  /* Your App */
}
```

6) Modificar as configurações do json ** ( app.json )**
```javascript
{
  "expo": {
    "web": {
      "bundler": "metro"
    }
  }
}
```

**Com isso o Nativewind estará funcionando no seu projeto**

## Sintaxe Completa

### Layout e Espaçamento
```javascript
<View className="flex-1 justify-center items-center p-4 gap-2">
  <Text className="mb-4">Exemplo</Text>
</View>
```

#### Flexbox
- **flex-1**: ocupa todo o espaço disponível
- **flex-row**: direção horizontal
- **flex-col**: direção vertical (padrão)
- **justify-start, justify-center, justify-end**: alinhamento no eixo principal
- **justify-between, justify-around, justify-evenly**: distribuição no eixo principal
- **items-start, items-center, items-end**: alinhamento no eixo transversal
- **items-stretch**: estica os itens no eixo transversal

#### Posicionamento
- **absolute, relative**: posicionamento
- **top-0, right-0, bottom-0, left-0**: posição absoluta
- **z-10, z-20, z-30**: índice de camadas

#### Padding e Margin
- **p-0 a p-96**: padding em todos os lados
- **px-4, py-2**: padding horizontal/vertical
- **pt-2, pr-4, pb-6, pl-8**: padding específico por lado
- **m-0 a m-96**: margin em todos os lados  
- **mx-4, my-2**: margin horizontal/vertical
- **mt-2, mr-4, mb-6, ml-8**: margin específico por lado

#### Gap (Espaçamento entre filhos)
- **gap-0 a gap-96**: espaçamento geral
- **gap-x-4, gap-y-2**: espaçamento horizontal/vertical

### Cores de Fundo
```javascript
<View className="bg-red-500 bg-blue-200 bg-gray-800">
  <Text>Cores de fundo</Text>
</View>
```

#### Paleta de cores disponíveis:
- **Cinza**: bg-gray-50, bg-gray-100, bg-gray-200, ..., bg-gray-900
- **Vermelho**: bg-red-50, bg-red-100, bg-red-200, ..., bg-red-900
- **Azul**: bg-blue-50, bg-blue-100, bg-blue-200, ..., bg-blue-900
- **Verde**: bg-green-50, bg-green-100, bg-green-200, ..., bg-green-900
- **Amarelo**: bg-yellow-50, bg-yellow-100, bg-yellow-200, ..., bg-yellow-900
- **Roxo**: bg-purple-50, bg-purple-100, bg-purple-200, ..., bg-purple-900
- **Rosa**: bg-pink-50, bg-pink-100, bg-pink-200, ..., bg-pink-900
- **Laranja**: bg-orange-50, bg-orange-100, bg-orange-200, ..., bg-orange-900
- **Índigo**: bg-indigo-50, bg-indigo-100, bg-indigo-200, ..., bg-indigo-900
- **Especiais**: bg-white, bg-black, bg-transparent

#### Cores customizadas:
```javascript
<View className="bg-[#ff6b6b] bg-[rgb(255,107,107)]">
  <Text>Cores personalizadas</Text>
</View>
```

### Tipografia
```javascript
<Text className="text-xl font-bold text-gray-700 text-center">
  Texto Estilizado
</Text>
```

#### Tamanhos de Fonte
- **text-xs**: 12px
- **text-sm**: 14px
- **text-base**: 16px (padrão)
- **text-lg**: 18px
- **text-xl**: 20px
- **text-2xl**: 24px
- **text-3xl**: 30px
- **text-4xl**: 36px
- **text-5xl**: 48px
- **text-6xl**: 60px
- **text-7xl**: 72px
- **text-8xl**: 96px
- **text-9xl**: 128px

#### Peso das Fontes
- **font-thin**: 100
- **font-extralight**: 200
- **font-light**: 300
- **font-normal**: 400
- **font-medium**: 500
- **font-semibold**: 600
- **font-bold**: 700
- **font-extrabold**: 800
- **font-black**: 900

#### Cores de Texto
Mesma paleta das cores de fundo, mas usando **text-** ao invés de **bg-**:
```javascript
<Text className="text-red-500 text-blue-700 text-gray-600">
  Texto colorido
</Text>
```

#### Alinhamento de Texto
- **text-left**: alinhado à esquerda
- **text-center**: centralizado
- **text-right**: alinhado à direita
- **text-justify**: justificado

#### Decoração de Texto
- **underline**: sublinhado
- **line-through**: riscado
- **no-underline**: remove sublinhado

#### Transformação de Texto
- **uppercase**: MAIÚSCULO
- **lowercase**: minúsculo
- **capitalize**: Primeira Letra Maiúscula
- **normal-case**: texto normal

#### Altura da Linha (Line Height)
- **leading-3**: 0.75rem
- **leading-4**: 1rem
- **leading-5**: 1.25rem
- **leading-6**: 1.5rem
- **leading-7**: 1.75rem
- **leading-8**: 2rem
- **leading-9**: 2.25rem
- **leading-10**: 2.5rem
- **leading-none**: 1
- **leading-tight**: 1.25
- **leading-snug**: 1.375
- **leading-normal**: 1.5
- **leading-relaxed**: 1.625
- **leading-loose**: 2

### Tamanhos (Width e Height)
```javascript 
<View className="w-32 h-32 bg-purple-300 rounded-lg" />
```

#### Largura (Width)
- **w-0 a w-96**: tamanhos fixos em rem
- **w-auto**: automático
- **w-px**: 1px
- **w-0.5**: 0.125rem (2px)
- **w-1.5**: 0.375rem (6px)
- **w-2.5**: 0.625rem (10px)
- **w-3.5**: 0.875rem (14px)
- **w-full**: 100%
- **w-screen**: 100vw
- **w-1/2**: 50%
- **w-1/3**: 33.333333%
- **w-2/3**: 66.666667%
- **w-1/4**: 25%
- **w-3/4**: 75%
- **w-1/5**: 20%
- **w-2/5**: 40%
- **w-3/5**: 60%
- **w-4/5**: 80%
- **w-1/6**: 16.666667%
- **w-5/6**: 83.333333%

#### Altura (Height)
Mesmas opções da largura, mas usando **h-** ao invés de **w-**

#### Tamanhos Personalizados
```javascript
<View className="w-[250px] h-[150px] bg-blue-400" />
<View className="w-[50vw] h-[30vh] bg-green-400" />
<View className="w-[75%] h-[200px] bg-red-400" />
```

### Min/Max Width e Height
```javascript
<View className="min-w-32 max-w-96 min-h-24 max-h-screen">
  <Text>Com limites de tamanho</Text>
</View>
```

### Bordas
```javascript
<View className="border-2 border-red-500 border-solid rounded-lg border-t-4">
  <Text>Com bordas</Text>
</View>
```

#### Largura da Borda
- **border**: 1px
- **border-0**: sem borda
- **border-2**: 2px
- **border-4**: 4px
- **border-8**: 8px
- **border-t, border-r, border-b, border-l**: bordas específicas por lado

#### Cores de Borda
Mesma paleta das outras cores, usando **border-**:
- **border-gray-300**, **border-red-500**, **border-blue-700**, etc.

#### Estilo da Borda
- **border-solid**: sólida
- **border-dashed**: tracejada
- **border-dotted**: pontilhada
- **border-double**: dupla

#### Cantos Arredondados
- **rounded-none**: sem arredondamento
- **rounded-sm**: 0.125rem
- **rounded**: 0.25rem
- **rounded-md**: 0.375rem
- **rounded-lg**: 0.5rem
- **rounded-xl**: 0.75rem
- **rounded-2xl**: 1rem
- **rounded-3xl**: 1.5rem
- **rounded-full**: totalmente arredondado
- **rounded-t-lg, rounded-r-lg, rounded-b-lg, rounded-l-lg**: cantos específicos
- **rounded-tl-lg, rounded-tr-lg, rounded-bl-lg, rounded-br-lg**: cantos individuais

### Sombras
```javascript
<View className="bg-white shadow-md rounded-lg p-4">
  <Text>Sombra suave</Text>
</View>
```

#### Tipos de Sombra
- **shadow-sm**: sombra pequena
- **shadow**: sombra padrão
- **shadow-md**: sombra média
- **shadow-lg**: sombra grande
- **shadow-xl**: sombra extra grande
- **shadow-2xl**: sombra muito grande
- **shadow-none**: sem sombra

#### Cores de Sombra
```javascript
<View className="shadow-lg shadow-red-500/25">
  <Text>Sombra colorida</Text>
</View>
```

### Opacidade
```javascript
<View className="bg-blue-500 opacity-75">
  <Text>75% de opacidade</Text>
</View>
```

- **opacity-0**: 0%
- **opacity-5**: 5%
- **opacity-10**: 10%
- **opacity-20**: 20%
- **opacity-25**: 25%
- **opacity-30**: 30%
- **opacity-40**: 40%
- **opacity-50**: 50%
- **opacity-60**: 60%
- **opacity-70**: 70%
- **opacity-75**: 75%
- **opacity-80**: 80%
- **opacity-90**: 90%
- **opacity-95**: 95%
- **opacity-100**: 100%

### Overflow
```javascript
<View className="overflow-hidden rounded-lg">
  <Text>Conteúdo cortado</Text>
</View>
```

- **overflow-visible**: visível (padrão)
- **overflow-hidden**: oculto
- **overflow-scroll**: com scroll

### Estados Interativos
```javascript
<Pressable className="bg-blue-500 active:bg-blue-700 opacity-100 active:opacity-75">
  <Text>Botão Interativo</Text>
</Pressable>
```

#### Estados Disponíveis
- **active:**: quando pressionado
- **focus:**: quando focado
- **disabled:**: quando desabilitado

### Responsividade
```javascript
<View className="w-full sm:w-1/2 md:w-1/3 lg:w-1/4">
  <Text>Responsivo</Text>
</View>
```

#### Breakpoints
- **sm**: 640px e acima
- **md**: 768px e acima
- **lg**: 1024px e acima
- **xl**: 1280px e acima
- **2xl**: 1536px e acima

### Valores Arbitrários
Para qualquer propriedade, você pode usar valores customizados:
```javascript
<View className="w-[350px] h-[200px] bg-[#ff6b6b] rounded-[20px] p-[15px] m-[10px]">
  <Text className="text-[18px] text-[#333] leading-[1.6]">
    Valores personalizados
  </Text>
</View>
```

### Transformações
```javascript
<View className="rotate-45 scale-110 translate-x-4 translate-y-2">
  <Text>Transformado</Text>
</View>
```

#### Rotação
- **rotate-0** a **rotate-180**
- **-rotate-180** a **-rotate-0** (valores negativos)

#### Escala
- **scale-0** a **scale-150**
- **scale-x-**, **scale-y-** para eixos específicos

#### Translação
- **translate-x-**, **translate-y-** para movimento
- Valores podem ser negativos: **-translate-x-4**

### Exemplo Completo
```javascript
import React from 'react';
import { View, Text, Pressable } from 'react-native';

export default function ExemploCompleto() {
  return (
    <View className="flex-1 bg-gray-100 p-6">
      <View className="bg-white rounded-xl shadow-lg p-6 mb-4">
        <Text className="text-2xl font-bold text-gray-800 mb-2">
          Título Principal
        </Text>
        <Text className="text-base text-gray-600 leading-relaxed mb-4">
          Este é um exemplo de como usar o Nativewind com diversas classes
          de estilização do Tailwind CSS.
        </Text>
        
        <View className="flex-row gap-3">
          <Pressable className="flex-1 bg-blue-500 active:bg-blue-600 rounded-lg py-3 px-4">
            <Text className="text-white font-semibold text-center">
              Botão Primário
            </Text>
          </Pressable>
          
          <Pressable className="flex-1 border-2 border-blue-500 rounded-lg py-3 px-4 active:bg-blue-50">
            <Text className="text-blue-500 font-semibold text-center">
              Botão Secundário
            </Text>
          </Pressable>
        </View>
      </View>
      
      <View className="bg-gradient-to-r from-purple-500 to-pink-500 rounded-xl p-6">
        <Text className="text-white text-xl font-bold">
          Card com Gradiente
        </Text>
        <Text className="text-white/80 mt-2">
          Usando cores personalizadas e opacidade
        </Text>
      </View>
    </View>
  );
}
```
</details>

<details>
<summary> Expo Maps </summary>

[Tutorial em vídeo](https://youtu.be/jkY_M73GFQo)

Instalar Node.js

Baixe e instale o Node.js em https://nodejs.org

Depois, confirme a instalação no terminal:

<img width="209" height="223" alt="carbon (3)" src="https://github.com/user-attachments/assets/100b1b7f-e27b-404f-8fd0-7489e612be46" />

Instalar o Expo CLI

No terminal, digite:

<img width="344" height="205" alt="carbon (2)" src="https://github.com/user-attachments/assets/fe9cba2e-0766-41c8-9241-0a781117a21d" />

Criar o projeto Expo

<img width="403" height="242" alt="carbon (4)" src="https://github.com/user-attachments/assets/8e542231-ca69-4108-a350-ed0434635010" />

Isso abrirá um QR Code no terminal.

Instale o app Expo Go no seu celular e escaneie o código para ver o app rodando.

Usaremos o React Native Maps, que funciona bem com Expo.

<img width="436" height="205" alt="carbon (5)" src="https://github.com/user-attachments/assets/cc220f3c-a7cd-471e-b332-0b7a97549573" />

Conteúdo da aplicação exemplo:

<img width="731" height="838" alt="carbon (6)" src="https://github.com/user-attachments/assets/32c66040-59b1-40e8-9511-f1310a9f0f36" />

Salve o arquivo.

No terminal, o Expo recarregará automaticamente.

Abra o app Expo Go no celular e veja o mapa funcionando.

</details>