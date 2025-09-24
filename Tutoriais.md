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
![Resultado](./images/hello_world.jpg)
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

<summary> Nativewind || Tailwind CSS</summary>

#  Nativewind | Tailwind 

## Introdução

- O **Nativewind** é uma biblioteca que compila a sintaxe de estilização do Tailwind para o formato compatível com o **React Native** ( Style Sheets )

- Tendo em vista que nesse projeto ele será a principal maneira de estilização dos componentes, será anexado abaixo o passo a passo para instalar ele, assim como também um guia básico da sintaxe dele

## Video

[Tutorial em Video](www.aaa.com)

## Instalação

 1) Será preciso instalar o Nativewind assim como suas dependências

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

 ```javascript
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


</details>
