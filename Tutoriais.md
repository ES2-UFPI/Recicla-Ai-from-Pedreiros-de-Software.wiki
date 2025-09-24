# Tutoriais das Tecnologias Utilizadas



<details>

<summary> Exemplo de Persistência </summary>

Para salvar nossos dados iremos utilizar o Supabase, tanto para Auth como para Banco de dados (no fundo é Postgres).

## Video

[Tutorial em Video](www.aaa.com)

## Configuraçao Inicial

- Adicionar dependecias do Supabase ao nosso projeto.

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
</details>
