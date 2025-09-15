# Free-Cash-expo-starte// RewardPlay-Expo-Starter
// Proyecto Expo (React Native) - Starter
// Contenido: package.json, App.js, /screens/LoginScreen.js, /screens/HomeScreen.js, /components/Header.js
// Instrucciones: pegar en un repo Expo (expo init), o crear los archivos en un proyecto nuevo.

/* ---------- package.json ---------- */
{
  "name": "rewardplay-starter",
  "version": "1.0.0",
  "main": "node_modules/expo/AppEntry.js",
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web"
  },
  "dependencies": {
    "expo": "~48.0.0",
    "react": "18.2.0",
    "react-native": "0.71.8",
    "@react-navigation/native": "^6.1.6",
    "@react-navigation/native-stack": "^6.9.12",
    "@react-native-async-storage/async-storage": "^1.17.11"
  }
}

/* ---------- Instrucciones rápidas ----------
1) Instalar Expo (si no lo tenés): npm install -g expo-cli
2) Crear proyecto: expo init rewardplay-starter  (escoge "blank (TypeScript)" o "blank")
3) Reemplazar/App.js y crear los archivos /screens y /components según abajo.
4) Instalar dependencias: 
   npm install @react-navigation/native @react-navigation/native-stack @react-native-async-storage/async-storage
   expo install react-native-screens react-native-safe-area-context
5) Ejecutar: npm start o expo start

Sigue las instrucciones que aparecen en la terminal para abrir el emulador o el Expo Go en tu celular.

--- Archivos ---
*/

/* ---------- App.js ---------- */
import React, { useEffect, useState } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { ActivityIndicator, View } from 'react-native';

import LoginScreen from './screens/LoginScreen';
import HomeScreen from './screens/HomeScreen';

const Stack = createNativeStackNavigator();

export default function App() {
  const [initialRoute, setInitialRoute] = useState(null);

  useEffect(() => {
    (async () => {
      try {
        const token = await AsyncStorage.getItem('@rp_token');
        setInitialRoute(token ? 'Home' : 'Login');
      } catch (e) {
        setInitialRoute('Login');
      }
    })();
  }, []);

  if (!initialRoute) return (
    <View style={{flex:1,justifyContent:'center',alignItems:'center'}}>
      <ActivityIndicator size="large" />
    </View>
  );

  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName={initialRoute} screenOptions={{headerShown:false}}>
        <Stack.Screen name="Login" component={LoginScreen} />
        <Stack.Screen name="Home" component={HomeScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

/* ---------- /screens/LoginScreen.js ---------- */
import React, { useState } from 'react';
import { View, Text, TextInput, TouchableOpacity, StyleSheet, KeyboardAvoidingView, Platform, Alert } from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function LoginScreen({ navigation }) {
  const [email, setEmail] = useState('');
  const [name, setName] = useState('');

  async function handleLogin() {
    if (!email.trim() || !name.trim()) {
      Alert.alert('Faltan datos', 'Por favor ingresa nombre y email');
      return;
    }

    // Aquí simulamos un login: en producción llamarías a tu backend
    const fakeToken = 'token-' + Date.now();
    const user = { name, email, points: 0 };
    await AsyncStorage.setItem('@rp_token', fakeToken);
    await AsyncStorage.setItem('@rp_user', JSON.stringify(user));

    navigation.replace('Home');
  }

  return (
    <KeyboardAvoidingView behavior={Platform.OS === 'ios' ? 'padding' : 'height'} style={styles.container}>
      <View style={styles.card}>
        <Text style={styles.title}>RewardPlay - Demo</Text>
        <Text style={styles.subtitle}>Regístrate para empezar a ganar puntos</Text>

        <TextInput style={styles.input} placeholder="Nombre" value={name} onChangeText={setName} />
        <TextInput style={styles.input} placeholder="Email" value={email} onChangeText={setEmail} keyboardType="email-address" />

        <TouchableOpacity style={styles.button} onPress={handleLogin}>
          <Text style={styles.buttonText}>Crear cuenta</Text>
        </TouchableOpacity>

        <Text style={styles.small}>Demo: no requiere contraseña. En producción usa auth segura.</Text>
      </View>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: {flex:1,justifyContent:'center',alignItems:'center',backgroundColor:'#f3f4f6'},
  card: {width:'92%',maxWidth:420,backgroundColor:'white',padding:20,borderRadius:12,shadowColor:'#000',shadowOpacity:0.05,shadowRadius:10,elevation:3},
  title: {fontSize:22,fontWeight:'700',marginBottom:6},
  subtitle: {fontSize:13,color:'#6b7280',marginBottom:12},
  input: {borderWidth:1,borderColor:'#e5e7eb',padding:10,borderRadius:8,marginBottom:10},
  button: {backgroundColor:'#0ea5e9',padding:12,borderRadius:8,alignItems:'center',marginTop:6},
  buttonText: {color:'white',fontWeight:'600'},
  small: {marginTop:10,fontSize:12,color:'#9ca3af',textAlign:'center'}
});

/* ---------- /screens/HomeScreen.js ---------- */
import React, { useEffect, useState } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, Alert } from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function HomeScreen({ navigation }) {
  const [user, setUser] = useState(null);
  const [points, setPoints] = useState(0);

  useEffect(() => {
    const unsub = navigation.addListener('focus', async () => {
      const u = await AsyncStorage.getItem('@rp_user');
      const parsed = u ? JSON.parse(u) : null;
      setUser(parsed);
      setPoints(parsed?.points || 0);
    });
    return unsub;
  }, [navigation]);

  async function earnPoints(amount = 10) {
    const newPoints = points + amount;
    setPoints(newPoints);
    const updated = { ...user, points: newPoints };
    setUser(updated);
    await AsyncStorage.setItem('@rp_user', JSON.stringify(updated));
  }

  async function handleRedeem() {
    if (points < 100) {
      Alert.alert('Puntos insuficientes', 'Necesitas al menos 100 puntos para canjear');
      return;
    }

    // En producción: crear endpoint /redeem que inicie proceso de pago
    Alert.alert('Canje realizado', 'Solicitud de canje enviada. (Demo)');
    const rem = points - 100;
    setPoints(rem);
    const updated = { ...user, points: rem };
    setUser(updated);
    await AsyncStorage.setItem('@rp_user', JSON.stringify(updated));
  }

  async function logout() {
    await AsyncStorage.removeItem('@rp_token');
    await AsyncStorage.removeItem('@rp_user');
    navigation.replace('Login');
  }

  if (!user) return null;

  return (
    <View style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.welcome}>Hola, {user.name}</Text>
        <TouchableOpacity onPress={logout} style={styles.logoutBtn}><Text style={styles.logoutText}>Cerrar sesión</Text></TouchableOpacity>
      </View>

      <View style={styles.card}>
        <Text style={styles.cardTitle}>Tus puntos</Text>
        <Text style={styles.points}>{points}</Text>

        <TouchableOpacity style={styles.earnBtn} onPress={() => earnPoints(10)}>
          <Text style={styles.earnText}>Jugar y ganar +10</Text>
        </TouchableOpacity>

        <TouchableOpacity style={styles.redeemBtn} onPress={handleRedeem}>
          <Text style={styles.redeemText}>Canjear 100 puntos</Text>
        </TouchableOpacity>
      </View>

      <View style={styles.footer}>
        <Text style={styles.small}>Demo: esto es un MVP. Integrar ad networks y validación de ofertas en backend.</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {flex:1,backgroundColor:'#f8fafc',padding:16},
  header: {flexDirection:'row',justifyContent:'space-between',alignItems:'center',marginVertical:8},
  welcome: {fontSize:20,fontWeight:'700'},
  logoutBtn: {padding:6},
  logoutText: {color:'#ef4444',fontWeight:'600'},
  card: {backgroundColor:'white',padding:20,borderRadius:12,shadowColor:'#000',shadowOpacity:0.03,shadowRadius:8,elevation:2},
  cardTitle: {fontSize:16,color:'#374151',marginBottom:6},
  points: {fontSize:36,fontWeight:'800',color:'#0ea5e9'},
  earnBtn: {marginTop:16,backgroundColor:'#10b981',padding:12,borderRadius:8,alignItems:'center'},
  earnText: {color:'white',fontWeight:'700'},
  redeemBtn: {marginTop:10,backgroundColor:'#6366f1',padding:12,borderRadius:8,alignItems:'center'},
  redeemText: {color:'white',fontWeight:'700'},
  footer: {marginTop:20,alignItems:'center'},
  small: {fontSize:12,color:'#6b7280'}
});

/* ---------- Notas y próximos pasos recomendados ----------
- Este starter usa almacenamiento local (AsyncStorage) y simulación de login. Necesitas un backend real para autenticación segura, validación de tareas/ofertas y manejo de canjes.
- Para integrar ofertas reales y anuncios: investigar Offerwalls y ad networks (Tapjoy, AdGateMedia, IronSource, Unity Ads) y seguir sus SDKs / endpoints.
- Seguridad: implementar verificación en servidor (server-to-server callbacks) para evitar fraude.
- Pagos: integrar PayPal Payouts, Coinbase Commerce, o proveedores de gift cards según las recompensas que quieras ofrecer.

Si querés, en el siguiente paso puedo:
1) Generar el backend (Node.js + Express) con rutas /register, /login, /user/points, /redeem y conexión a MongoDB.
2) Añadir integración ejemplo con una ad network (mock) o mostrar cómo validar rewards con webhooks.
3) Mejorar la UI y añadir navegación hacia pantalla de ofertas.

Decime qué querés que haga ahora y lo creo en seguida.
*/
