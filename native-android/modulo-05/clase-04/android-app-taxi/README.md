# Android App Taxi — OTP, menú, registro, sesión, mapa con GPS, segundo plano, push, foto de perfil, animaciones, diseño adaptativo, accesibilidad, pruebas y viajes en tiempo real

App Android (Kotlin + Jetpack Compose) que implementa el **inicio de sesión por OTP** contra el backend NestJS de [`../backend-app-taxi`](../backend-app-taxi/README.md): el pasajero ingresa su teléfono, recibe un código de 4 dígitos por SMS, lo valida y entra a **Home** (pasajero activo) o al **registro** (pasajero nuevo). Desde Home se abre un **menú** que se guarda en una base de datos local con **Room** y sigue visible sin conexión. El **registro** de 2 pasos guarda su avance en **SharedPreferences** y se retoma si la app se cierra. La capa de red (Retrofit + OkHttp) **renueva la sesión sola** con el refresh token cuando el access token vence. **Home es un mapa** (Google Maps para Compose) que pide el permiso de ubicación, obtiene la posición con **FusedLocationProviderClient** y la dibuja con su círculo de precisión, mostrando uno de cuatro estados: `Idle`, `Permission`, `Success` o `Error`. Mientras Home está abierto, un **Foreground Service** de tipo `location` sigue recibiendo posiciones aunque la app pase a segundo plano y lo avisa con una **notificación persistente**. Además recibe **notificaciones push** de Firebase Cloud Messaging: registra su token en el backend al entrar a Home, muestra cada push en el canal «Viajes y avisos» y, al tocarlo, abre la pantalla de su `deeplink`. Desde «Mi perfil» el pasajero **sube su foto a Firebase Storage** con barra de progreso, autorizado por un *custom token* que firma el backend. Todas las features tienen **animaciones de Compose**: transiciones entre pantallas, logo con rebote, casillas OTP que reaccionan y tiemblan con un código inválido, pulso mientras se busca el GPS, menú en cascada y avatar que se encoge mientras sube la foto. Además es **adaptativa y accesible**: con el teléfono horizontal o en tablet, «Generar OTP» y «Mi perfil» pasan a dos paneles y los formularios no se estiran; TalkBack lee encabezados, casillas OTP y filas agrupadas; los botones y campos crecen con la fuente grande; tiene **modo oscuro** con tokens de `MaterialTheme.colorScheme` y está **traducida al inglés** con recursos `values-en/` e idioma por app (Android 13+). El flujo de inicio de sesión está **cubierto por pruebas** en los tres niveles: casos de uso y ViewModel en la JVM (con fakes y con MockK), pantallas con Compose Test y una prueba de integración de la `Route` con el ViewModel real y un repositorio falso. Por último, el pasajero **pide viajes en tiempo real**: toca el mapa para elegir destino, ve la ruta calculada con OSRM y la tarifa sugerida, solicita el viaje y recibe las **ofertas de los conductores por Socket.IO** sin recargar nada; al aceptar una sigue al conductor en el mapa, ve cada cambio de estado y al final lo califica.

---

## 1. Stack técnico, arquitectura y paradigma Clean

### Stack técnico

| Área | Tecnología | Versión | Para qué se usa |
| --- | --- | --- | --- |
| Build | Android Gradle Plugin (Kotlin integrado) | 9.3.3 | Compilación; AGP 9 ya no requiere el plugin `kotlin-android` |
| Build | Gradle Wrapper | 9.7.1 | — |
| Lenguaje | Kotlin / KSP | 2.4.20 / 2.3.12 | KSP genera el código de Hilt y de Room |
| UI | Jetpack Compose (BOM) + Material 3 | 2026.09.00 | Pantallas declarativas |
| UI | `material-icons-core` | (BOM) | Íconos de los toasts y del menú |
| UI | Activity Compose / Core KTX | 1.13.0 / 1.19.0 | `setContent`, *edge-to-edge*, extensiones |
| Estado | Lifecycle (`viewmodel-ktx`, `runtime-compose`) | 2.11.0 | `ViewModel`, `collectAsStateWithLifecycle()` |
| Navegación | Navigation Compose | 2.10.1 | `NavHost`, grafos anidados |
| DI | Hilt + `hilt-lifecycle-viewmodel-compose` | 2.60.1 / 1.4.0 | Inyección y `hiltViewModel()` |
| Red | Retrofit + `converter-gson` | 3.0.0 | Cliente HTTP declarativo y JSON |
| Red | OkHttp + `logging-interceptor` (`mockwebserver3` en pruebas) | 5.5.0 | Transporte, interceptores, `Authenticator`, log |
| Asincronía | Kotlin Coroutines + Flow (`-test` en pruebas) | 1.11.0 | Casos de uso como `Flow<State>` |
| Persistencia | Room 3 (`room3-runtime`, `room3-compiler`, plugin `androidx.room3`) | 3.0.3 | Caché local del menú (SQLite) |
| Persistencia | `SharedPreferences` | plataforma | Borrador del registro y sesión |
| Persistencia | Preferences DataStore (`datastore-preferences`) | 1.2.1 | Implementación alternativa de la sesión (`SessionStoreDataStore`) |
| Seguridad | `javax.crypto` + Android Keystore | plataforma | Tokens cifrados con AES-256-GCM |
| Ubicación | Google Play services Location (`play-services-location`) | 21.4.0 | `FusedLocationProviderClient`, `LocationRequest`, `Priority` |
| Ubicación | `kotlinx-coroutines-play-services` | 1.11.0 | `Task.await()` para usar las APIs de Play services con corrutinas |
| Mapa | Maps Compose (`maps-compose`, trae `play-services-maps`) | 9.0.1 | `GoogleMap`, `Circle`, `MarkerComposable`, `CameraPositionState` |
| Push | Firebase BoM + `firebase-messaging` | 35.0.2 | `FirebaseMessagingService`, token FCM |
| Push | Plugin `com.google.gms.google-services` | 4.5.0 | Lee `app/google-services.json`; se aplica solo si el archivo existe |
| Archivos | `firebase-storage` + `firebase-auth` (BoM) | 35.0.2 | `putBytes` con progreso; `signInWithCustomToken` solo para autorizar la subida |
| Imágenes | Coil 3 (`coil-compose`, `coil-network-okhttp`) | 3.6.3 | `AsyncImage` de la foto de perfil |
| Tiempo real | `io.socket:socket.io-client` (sin `org.json`, Android ya lo trae) | 2.1.2 | Socket autenticado contra el namespace `/realtime` del backend |
| Pruebas | JUnit 4 · `kotlinx-coroutines-test` · MockK · MockWebServer · Compose UI Test (`ui-test-junit4`) | 4.13.2 · 1.11.0 · 1.14.11 · 5.5.0 · BOM | JVM, corrutinas, mocks, HTTP simulado y pantallas |
| SDK | compileSdk / targetSdk / minSdk | 37 / 37 / 29 | — |
| JDK | Java | 17 | — |

**Requisitos:** Android Studio 2026.1 o superior (soporta AGP 9.3), JDK 17, SDK Platform 37, un dispositivo o emulador API 29+ **con Google Play services** y una API key de Maps SDK for Android (ver [Arranque rápido](#arranque-rápido)).

### Arquitectura: MVVM

| Pieza | Responsabilidad | En este proyecto |
| --- | --- | --- |
| **View** (Composable) | Dibuja el estado y emite eventos. No decide nada | `SignInGenerateOtpScreen`, `HomeScreen`, `MenuScreen` |
| **ViewModel** | Recibe eventos, ejecuta casos de uso y expone un `StateFlow` de solo lectura | `SignInViewModel`, `HomeViewModel`, `MenuViewModel` |
| **Model** | Reglas de negocio y datos, detrás de casos de uso | `OtpValidateUseCase`, `AuthRepository` |

Cada pantalla se divide en `…Route` (obtiene el ViewModel con Hilt, recolecta el estado y maneja efectos como navegar) y `…Screen` (sin Hilt, solo recibe estado y callbacks). Así cada estado tiene su `@Preview`.

### Paradigma Clean

![Arquitectura Clean](docs/gif/clean-architecture.gif)

| Capa | Contiene | Depende de | No puede conocer |
| --- | --- | --- | --- |
| **presentation** | Composables, ViewModels, navegación | domain | Retrofit, DTOs, `SharedPreferences` |
| **domain** | Casos de uso, modelos, interfaces de repositorio, `DomainException` | nada (Kotlin puro + Flow) | Android, Retrofit, Gson, Compose |
| **data** | Implementaciones de repositorio, APIs Retrofit, DTOs, entidades y DAOs de Room, mappers, almacenamiento | domain | presentation |

**Regla de dependencia:** las flechas apuntan hacia el dominio. El dominio **define** contratos (`AuthRepository`, `SessionStore`) y la capa de datos los **implementa**. Por eso un caso de uso se prueba en la JVM con un fake, sin red ni emulador, y se puede cambiar Retrofit por Ktor sin tocar la UI.

---

## 2. Organización del código: Core, Commons y Features

![Core, Commons y Features](docs/gif/modules.gif)

| Paquete | Qué va aquí | Criterio para decidir | Ejemplos |
| --- | --- | --- | --- |
| **`core`** | Infraestructura **transversal** que toda la app necesita una sola vez | Si falta, ninguna feature funciona | Red, sesión cifrada, base de datos Room, socket de tiempo real, `DomainException`, `MainActivity`, navegación, tema |
| **`commons`** | Piezas **reutilizables sin reglas de negocio** | Lo usan dos o más features y no sabe de qué flujo forma parte | Toasts, botones, inputs, `Passenger` |
| **`features`** | Un **flujo vertical** por funcionalidad, con sus propias capas | Tiene sentido de negocio propio | `splash`, `signin`, `signup`, `home` (mapa y GPS), `menu`, `profile` (foto), `trip` (viajes) |

Reglas de comunicación:

| Dirección | ¿Permitido? | Por qué |
| --- | --- | --- |
| feature → core | Sí | Usa red, sesión y navegación |
| feature → commons | Sí | Reutiliza componentes visuales y modelos compartidos |
| commons → core | Solo el tema (colores) | Los componentes necesitan `ColorPrimary`, `ColorError`… |
| feature → feature | **No** | Acopla flujos. Lo compartido sube a `commons` o `core` |
| core → feature / commons → feature | **No** | La base no puede depender de lo que se construye encima |

```
com/example/android/
├─ AppMain.kt                     // @HiltAndroidApp
├─ core/
│  ├─ data/                       // NetworkModule, HeadersInterceptor, AuthInterceptor, TokenAuthenticator, TokenRefresher,
│  │                              // RefreshApi, ErrorMapper, SafeCall, SecurityModule, SessionExpirationImpl,
│  │                              // SessionStoreEncryptedPrefs, SessionStoreDataStore, AppDatabase, DatabaseModule,
│  │                              // RealtimeModule, realtime/SocketIoRealtimeClient
│  ├─ domain/                     // SessionStore, SessionExpiration, LocalCache, DomainException, realtime/RealtimeClient
│  └─ presentation/               // activity/MainActivity, theme/
├─ commons/
│  ├─ data/remote/dto/            // PassengerDto + toDomain()
│  ├─ domain/                     // model/Passenger, enum/PassengerStatusEnum
│  └─ presentation/               // AppToast, PrimaryButton, PhoneInputField, TextInputField, OtpCodeInput, SystemBars, PhoneFormat, Motion, Adaptive
└─ features/
   ├─ splash/{domain,presentation}/ + SplashModule.kt
   ├─ signin/{data,domain,presentation}/ + SignInModule.kt
   ├─ signup/{data,domain,presentation}/ + SignUpModule.kt
   ├─ home/{data,domain,presentation}/ + HomeModule.kt   // mapa, permisos y ubicación
   ├─ menu/{data,domain,presentation}/ + MenuModule.kt
   ├─ profile/{data,domain,presentation}/ + ProfileModule.kt   // foto con Firebase Storage
   └─ trip/{data,domain,presentation}/ + TripModule.kt   // viajes y ofertas en tiempo real
```

Cada feature con pantallas tiene sus textos en `features/<feature>/presentation/res/values/strings.xml` (español, idioma por defecto) y `values-en/strings.xml` (inglés). `app/build.gradle.kts` registra esas carpetas en `sourceSets["main"].res.directories`.

---

## 3. Core

### 3.1 `core/data` — red

![Red: Retrofit, OkHttp y ErrorMapper](docs/gif/core-network.gif)

| Archivo | Qué hace |
| --- | --- |
| `NetworkModule.kt` | Módulo Hilt `@Singleton` con **dos clientes**: el público (`@PublicClient`: timeouts de 10 s, `HeadersInterceptor` y logging) y el autenticado, que parte del público con `newBuilder()` y agrega `AuthInterceptor` y `TokenAuthenticator`. Un `Retrofit` por cliente |
| `HeadersInterceptor.kt` | Agrega a toda petición `Accept`, `Accept-Language: es`, `User-Agent: AppTaxi-Android/<versión>` y un `X-Request-Id` único (el backend lo usa como id de traza en sus logs) |
| `AuthInterceptor.kt` | Agrega `Authorization: Bearer <token>` si `SessionStore` tiene un access token. No lo envía a las rutas públicas `/auth/*` |
| `ErrorMapper.kt` | Traduce cualquier `Throwable` técnico a `DomainException` con un mensaje para el usuario |
| `SafeCall.kt` | `safeCall { }` compartido por los repositorios: aplica `ErrorMapper` y relanza la cancelación |

| Librería | Uso |
| --- | --- |
| `com.squareup.retrofit2:retrofit` 3.0.0 | Interfaces `@POST` con funciones `suspend` |
| `com.squareup.retrofit2:converter-gson` 3.0.0 | JSON ⇄ DTO; su `JsonParser` también lee el cuerpo de error |
| `com.squareup.okhttp3:okhttp` 5.5.0 | Transporte, interceptores y `Authenticator` (timeouts de conexión, lectura y escritura: 10 s) |
| `com.squareup.okhttp3:logging-interceptor` 5.5.0 | Log en Logcat: nivel `BODY` solo en `debug`, `NONE` en `release`; el token no aparece (el log va antes de `AuthInterceptor` y `Authorization` está redactado) |
| `com.squareup.okhttp3:mockwebserver3` 5.5.0 | Servidor HTTP falso para las pruebas JVM de la capa de red |
| `com.google.dagger:hilt-android` 2.60.1 | Provee cliente y Retrofit como singletons |

Cómo traduce `ErrorMapper` (el contrato completo, caso por caso, está en [«Contrato de la API con la app»](../backend-app-taxi/README.md#contrato-de-la-api-con-la-app)):

| Excepción | `DomainException` | Mensaje que ve el usuario |
| --- | --- | --- |
| `HttpException` 400 / 422 | `ValidationException` | `errors[0].message` o `message` del backend |
| `HttpException` 401 (después de intentar el refresh) | `UnauthorizedException` | `message` del backend o «Tu sesión expiró. Inicia sesión nuevamente» |
| `HttpException` otros 4xx (p. ej. 429) | `ClientException` | `message` del backend |
| `HttpException` 5xx | `ServerException` | «El servidor no está disponible. Inténtalo más tarde» (ignora el cuerpo) |
| `JsonParseException` / `MalformedJsonException` | `ServerException` | «No pudimos leer la respuesta del servidor» |
| `SocketTimeoutException` | `NetworkException` | «El servidor tardó demasiado en responder» |
| `IOException` | `NetworkException` | «No se pudo conectar con el servidor. Revisa tu conexión» |
| `CancellationException` | — (se relanza) | Nunca llega a la UI |

### 3.2 `core/data` — sesión

![Sesión cifrada con Keystore](docs/gif/core-session.gif)

| Archivo | Qué hace |
| --- | --- |
| `SecurityModule.kt` | Provee `SessionStore` (→ `SessionStoreEncryptedPrefs`) y `AuthInterceptor` como `@Singleton` |
| `SessionStoreEncryptedPrefs.kt` | Implementa `SessionStore`: cifra cada token antes de guardarlo en `SharedPreferences` y expone lecturas como `Flow` |
| `SessionStoreDataStore.kt` | La misma sesión con Preferences DataStore y el mismo cifrado. No está conectada en `SecurityModule`: se activa cambiando una línea y migra el XML existente. Comparación en el [README del módulo 3 · clase 02](../../../modulo-03/clase-02/README.md#datastore-en-el-proyecto-sessionstoredatastore) |

| Elemento | Valor |
| --- | --- |
| Algoritmo | `AES/GCM/NoPadding`, clave de 256 bits generada en `AndroidKeyStore` (alias `session_store_aes_key`); la clave nunca sale del Keystore |
| IV / tag | 12 bytes aleatorios por cifrado / 128 bits; AAD = nombre de la clave |
| Formato guardado | `Base64(IV ‖ texto cifrado)` en el archivo `session_store` |
| Lectura inválida | Valor corrupto, manipulado o cifrado con otra clave → `null` (sin sesión) |
| `registration_pending` | Booleano sin cifrar (no es un secreto) en el mismo archivo: `true` mientras el pasajero no termina su registro |

| Librería | Uso |
| --- | --- |
| `javax.crypto` + `java.security.KeyStore` | Cifrado y clave en hardware (sin dependencias extra) |
| `androidx.core:core-ktx` 1.19.0 | `prefs.edit { }` |
| `kotlinx-coroutines` 1.11.0 | `callbackFlow` para observar cambios y `Dispatchers.IO` al escribir |

### 3.3 `core/domain`

| Archivo | Qué define |
| --- | --- |
| `SessionStore.kt` | Contrato de sesión: `saveTokens`, `accessToken(): Flow<String?>`, `refreshToken()`, `setRegistrationPending`, `registrationPending(): Flow<Boolean>`, `clear()` |
| `LocalCache.kt` | Contrato para vaciar los datos locales al cerrar sesión |
| `SessionExpiration.kt` | Contrato de sesión expirada: `expire()` y `events: Flow<Unit>` para que la UI reaccione |
| `DomainException.kt` | Errores tipados (`Validation`, `Unauthorized`, `Client`, `Server`, `Network`, `Unknown`) con mensaje legible, y `Throwable.toDomainException()` |

Librerías: solo `kotlinx-coroutines-core` (para `Flow`). Sin Android, Retrofit ni Gson.

### 3.4 `core/presentation` — Activity, navegación y tema

![Navegación y back stack](docs/gif/core-navigation.gif)

| Archivo | Qué hace |
| --- | --- |
| `activity/MainActivity.kt` | `@AndroidEntryPoint`, *edge-to-edge* con barras transparentes, `AndroidTheme { AppRoot() }` y el `NavHost`. Observa `MainViewModel.sessionExpired`: si la sesión expira, navega a `auth_graph` limpiando el back stack y muestra un toast rojo 3 s |
| `activity/MainViewModel.kt` | Expone los eventos de `SessionExpiration` a la Activity |
| `activity/MainActivity.kt` → `Route` | Rutas tipadas como `sealed class` |
| `theme/Color.kt`, `Theme.kt`, `Type.kt` | Colores de marca (`ColorPrimary #7843E6`, `ColorSuccess`, `ColorError`) y dos `ColorScheme` (claro y oscuro). `AndroidTheme` elige uno con `isSystemInDarkTheme()`; el color dinámico (Android 12+) queda apagado para conservar la marca |

| Ruta | Grafo | Navega a | Back stack |
| --- | --- | --- | --- |
| `splash` | — | `auth_graph`, `sign_up_graph` o `home` tras 1,5 s, según la sesión | Limpia todo |
| `sign_in/generate` | `auth_graph` | `sign_in/validate/{phone}/{expiresAt}` | Conserva (se puede volver) |
| `sign_in/validate/{phone}/{expiresAt}` | `auth_graph` | `home` (ACTIVE) o `sign_up_graph` (INACTIVE_REGISTER) | Limpia todo |
| `sign_up/step1` → `sign_up/step2` | `sign_up_graph` | `home` cuando `PUT passenger/signup` responde 200 | Limpia todo al terminar |
| `home` | — | `menu` con el botón circular · `auth_graph` con el botón de salir (arriba a la derecha) | Conserva (menú) · Limpia todo (cerrar sesión) |
| `menu` | — | Vuelve a `home` con «Volver» o con la opción «Pedir taxi» | `popBackStack()` |

| Librería | Uso |
| --- | --- |
| `androidx.activity:activity-compose` 1.13.0 | `setContent`, `enableEdgeToEdge` |
| `androidx.navigation:navigation-compose` 2.10.1 | `NavHost`, `navigation(...)`, argumentos tipados |
| `hilt-android` 2.60.1 | `@AndroidEntryPoint` |
| Compose Material 3 | `MaterialTheme` |

### 3.5 `core/data` — base de datos local (Room)

| Archivo | Qué hace |
| --- | --- |
| `AppDatabase.kt` | `@Database` con la lista de entidades y la versión del esquema. Expone los DAOs (`menuDao()`) |
| `DatabaseModule.kt` | Módulo Hilt `@Singleton`: crea la base `app_taxi.db` con `Room.databaseBuilder` y provee `LocalCache` |
| `SafeCall.kt` | `safeCall { }`: traduce cualquier error con `ErrorMapper` y relanza `CancellationException`. Lo usan todos los repositorios |
| `core/domain/LocalCache.kt` | Contrato `fun interface LocalCache { suspend fun clear() }`; su implementación es `db.clearAllTables()` |

| Elemento | Valor |
| --- | --- |
| Librería | Room 3 (`androidx.room3:room3-runtime` y `room3-compiler` con KSP), paquete `androidx.room3` |
| Driver | `AndroidSQLiteDriver` (el SQLite del sistema); es el que usa Room si no se configura otro |
| Esquema exportado | `app/schemas/com.example.android.core.data.AppDatabase/1.json`, generado por el plugin `androidx.room3` (`room3 { schemaDirectory(...) }`). Se versiona en git |
| Hilos | Las funciones `suspend` y los `Flow` de los DAOs corren en `Dispatchers.IO` sin configurar nada |

`AppDatabase` y `MainActivity` (el `NavHost`) son los únicos puntos de `core` que conocen a las features: Room necesita la lista completa de entidades en una sola clase. Cada feature provee su propio DAO desde su módulo Hilt (`MenuModule.provideMenuDao`).

### 3.6 `core/data` — renovación de sesión (refresh token)

![Refresh token con una sola renovación](docs/gif/refresh-token.gif)

El access token dura 15 minutos. Cuando vence, el backend responde 401 y OkHttp llama al `Authenticator`, que pide tokens nuevos y repite la petición. El usuario no lo nota.

| Archivo | Qué hace |
| --- | --- |
| `TokenAuthenticator.kt` | `okhttp3.Authenticator`: ante un 401 pide a `TokenRefresher` un token vigente y reintenta **una vez**. Ignora las rutas `/auth/*` |
| `TokenRefresher.kt` | Renueva con un `Mutex` (*single-flight*): si varias peticiones fallan a la vez, solo la primera llama al backend; las demás reutilizan el token nuevo |
| `RefreshApi.kt`, `dto/RefreshRequest.kt`, `dto/RefreshResponse.kt` | `POST auth/refresh`. Usa el Retrofit **público** (`@PublicClient`), sin `AuthInterceptor` ni `Authenticator` |
| `SessionExpirationImpl.kt` | Implementa `SessionExpiration`: borra tokens y caché local y avisa a la UI |

| Resultado del refresh | Qué hace la app |
| --- | --- |
| 200 | Guarda el par nuevo y repite la petición original con el access token nuevo |
| 4xx (refresh token inválido o vencido) | La sesión expira: se borra todo y `MainActivity` navega a «Generar OTP» con un toast rojo |
| 5xx o sin red | No se toca la sesión: la petición original falla como error de red y se puede reintentar |
| El reintento vuelve a recibir 401 | No se intenta de nuevo (evita bucles) |

![Diseño: Sesión](docs/design/session.png)

---

## 4. Commons

### 4.1 `commons/presentation` — componentes

![Componentes que reaccionan al estado](docs/gif/commons-ui-states.gif)

| Componente | Qué hace | Lo usan |
| --- | --- | --- |
| `AppToast` / `ToastHost` | Toast verde (`Success`) o rojo (`Error`) bajo la barra de estado, animado y accesible (*live region*) | signin, home, menu, signup |
| `PrimaryButton` | Botón principal con estados `enabled` y `loading`; texto ↔ spinner con `AnimatedContent`. Deshabilitado = morado al 40 %. Altura **mínima** de 56 dp (`heightIn`): crece con la fuente grande | todas |
| `PhoneInputField` | Solo dígitos, máximo 9, prefijo `+51` visible al escribir | signin |
| `TextInputField` | Campo de texto con el mismo estilo: `maxLength`, tipo de teclado, mayúsculas y acción IME | signup |
| `OtpCodeInput` | 4 casillas con avance y retroceso automático de foco; el borde se anima con `animateColorAsState` y `animateDpAsState`. Cada casilla se anuncia en TalkBack como «Dígito 1 de 4» | signin |
| `Motion.kt` | Duraciones compartidas (`MOTION_SHORT_MS` 150, `MOTION_MEDIUM_MS` 300, `MOTION_LONG_MS` 600) y `Animatable.shake()` | todas |
| `NavigationBarStyle` | Color de los íconos de la barra de navegación (*edge-to-edge*); por defecto, oscuros en tema claro y claros en tema oscuro | todas |
| `Adaptive.kt` | `WidthClass` (`Compact` < 600 dp, `Medium` < 840 dp, `Expanded`), `widthClassOf(maxWidth)`, `CONTENT_MAX_WIDTH` (560 dp) y `COMPACT_MAX_HEIGHT` (480 dp) | signin, signup, home, menu, profile |
| `formatPeruPhone` | `987654321` → `+51 987 654 321` | signin |

| Librería | Uso |
| --- | --- |
| Compose UI + Material 3 (BOM 2026.09.00) | Componentes base, `BoxWithConstraints`, `semantics`, `minimumInteractiveComponentSize` |
| `androidx.compose.material:material-icons-core` | `CheckCircle` y `Warning` del toast |
| `androidx.compose.ui:ui-tooling-preview` | `@Preview` de cada componente |

Regla: ningún componente de `commons` conoce un ViewModel ni un caso de uso. Reciben valores y callbacks.

### 4.2 `commons/domain` y `commons/data`

| Archivo | Capa | Qué es |
| --- | --- | --- |
| `domain/model/Passenger.kt` | domain | Pasajero: `id`, `phoneNumber`, nombres, `email`, `photoUrl`, `status` |
| `domain/enum/PassengerStatusEnum.kt` | domain | `ACTIVE`, `INACTIVE_REGISTER`, `SUSPENDED` |
| `data/remote/dto/PassengerDto.kt` | data | Forma del JSON `user` del backend + `toDomain()` |

Están en `commons` porque los usarán otros flujos (registro, perfil), no solo signin. Librerías: ninguna propia (el DTO lo deserializa Gson desde `core/data`).

---

## 5. Features

### 5.1 `splash`

Muestra el logo (entra con rebote: `Animatable` + `spring`) y un spinner durante 1,5 s y `SplashViewModel` decide el destino con `GetStartDestinationUseCase`, que lee dos valores de `SessionStore`:

| Token guardado | `registration_pending` | Destino |
| --- | --- | --- |
| No | — | `auth_graph` (Generar OTP) |
| Sí | `true` | `sign_up_graph` (retoma el registro con el borrador guardado) |
| Sí | `false` | `home` |

![Diseño: Splash y Home](docs/design/splash-home.png)

### 5.2 `signin` — inicio de sesión con OTP

![Capas del feature signin](docs/gif/signin-layers.gif)

| Capa | Archivos | Responsabilidad |
| --- | --- | --- |
| presentation | `SignInGenerateOtpScreen`, `SignInValidateOtpScreen`, `SignInViewModel` | Formularios, cuenta regresiva, toasts, navegación |
| domain | `OtpGenerateUseCase`, `OtpValidateUseCase`, `AuthRepository`, `model/` | Anteponer `51`, guardar la sesión, decidir si va a registro y marcar `registration_pending` |
| data | `AuthApi`, `dto/`, `AuthRepositoryImpl` | Llamar al backend, mapear DTO → dominio, traducir errores |
| DI | `SignInModule` | Provee `AuthApi`, `AuthRepository` (la **interfaz**) y los casos de uso |

```kotlin
// domain: el contrato no conoce Retrofit ni DTOs
interface AuthRepository {
    suspend fun otpGenerate(phone: String): OtpGenerateResult
    suspend fun otpValidate(phone: String, code: String): OtpValidateResult
}

// domain: el caso de uso emite estados; los errores se capturan con el operador catch
operator fun invoke(phoneReq: String): Flow<OtpGenerateState> = flow {
    emit(OtpGenerateState.Loading)
    val result = repo.otpGenerate(phone = "$COUNTRY_CODE$phoneReq")
    emit(OtpGenerateState.Success(phone = phoneReq, expiresAt = result.expiresAt))
}.catch { emit(OtpGenerateState.Error(it.toDomainException().message)) }

// data: la implementación traduce errores y respeta la cancelación
private inline fun <T> safeCall(block: () -> T): T = try {
    block()
} catch (e: CancellationException) {
    throw e
} catch (t: Throwable) {
    throw ErrorMapper.map(t)
}
```

#### Pantalla «Generar OTP»

![Diseño: Generar OTP](docs/design/signin-generate-otp.png)

| Estado (`OtpGenerateState`) | Qué ve el usuario | Cómo sale del estado |
| --- | --- | --- |
| `Idle` | Formulario; «Ingresar» habilitado con 9 dígitos | Al pulsar «Ingresar» |
| `Loading` | Campo bloqueado y spinner en el botón (sin doble envío) | Respuesta del backend |
| `Success(phone, expiresAt)` | Navega a «Validar OTP», que muestra el toast verde «Enviamos un código al +51 …» | `clearGenerateState()` antes de navegar |
| `Error(message)` | Toast rojo con el mensaje del backend durante 3 s | Vuelve a `Idle` a los 3 s |

![Respuestas de POST /auth/otp-generate](docs/gif/signin-generate-http.gif)

#### Pantalla «Validar OTP»

![Diseño: Validar OTP](docs/design/signin-validate-otp.png)

| Estado | Qué ve el usuario |
| --- | --- |
| Código enviado (llegada desde «Generar») | Toast verde «Enviamos un código al +51 987 654 321», cuenta regresiva de 02:00 |
| `Idle` con código vigente | 4 casillas y «Puedes volver a enviar un código en mm:ss» |
| `OtpValidateState.Loading` | Spinner en «Validar»; no se puede reenviar |
| `OtpValidateState.Success(showRegister)` | Navega a Home (`false`) o a Registro (`true`) limpiando el back stack |
| `OtpValidateState.Error(message)` | Toast rojo 3 s (código inválido, 429 por intentos, 500 o sin red) |
| Código expirado | Aparece «Reenviar código» y «Validar» se deshabilita |
| Reenvío `OtpGenerateState.Loading` | «Enviando un nuevo código…» |
| Reenvío `OtpGenerateState.Success` | Toast verde «Te enviamos un nuevo código»; se limpian las casillas y se reinicia la cuenta |

![Respuestas de POST /auth/otp-validate](docs/gif/signin-validate-http.gif)

### 5.3 `signup` — registro en 2 pasos con borrador en SharedPreferences

![Borrador del registro en SharedPreferences](docs/gif/signup-draft-prefs.gif)

Se llega cuando el backend responde `user.status = INACTIVE_REGISTER` o cuando Splash encuentra un registro pendiente.

| Capa | Archivos | Responsabilidad |
| --- | --- | --- |
| presentation | `SignUpStep1Screen`, `SignUpStep2Screen`, `SignUpStepHeader`, `SignUpViewModel` | Formularios, validación visual, toast de error |
| domain | `SignUpDraft`, `SignUpDraftStore`, `SignUpRepository`, `GetSignUpDraftUseCase`, `SaveSignUpDraftUseCase`, `SignUpUseCase`, `SignUpRules` | Reglas de nombres y correo, enviar el borrador, marcar el registro como completo |
| data | `local/SignUpDraftStorePrefs`, `remote/SignUpApi`, `remote/dto/SignUpRequest`, `SignUpRepositoryImpl` | Archivo `signup_draft` de SharedPreferences y `PUT passenger/signup` |
| DI | `SignUpModule` | Provee el `SharedPreferences` del borrador (calificador `@SignUpDraftPrefs`), el store, la API, el repositorio y los casos de uso |

```kotlin
// domain: el contrato no conoce SharedPreferences
interface SignUpDraftStore {
    suspend fun get(): SignUpDraft
    suspend fun savePersonal(givenName: String, familyName: String)
    suspend fun saveEmail(email: String)
    suspend fun clear()
}

// domain: el registro envía lo que está guardado y limpia al terminar
operator fun invoke(): Flow<SignUpState> = flow {
    emit(SignUpState.Loading)
    val draft = draftStore.get()
    repo.signUp(draft.givenName.trim(), draft.familyName.trim(), draft.email.trim())
    session.setRegistrationPending(false)
    draftStore.clear()
    emit(SignUpState.Success)
}.catch { emit(SignUpState.Error(it.toDomainException().message)) }
```

![Diseño: Registro](docs/design/signup.png)

| Pantalla | Estado | Qué ve el usuario |
| --- | --- | --- |
| Paso 1 | Borrador vacío | Campos vacíos; «Continuar» deshabilitado hasta tener 2 caracteres en cada uno |
| Paso 1 | Borrador restaurado | Los nombres y apellidos escritos antes de cerrar la app |
| Paso 2 | `SignUpState.Idle` | Saludo con el nombre del borrador; «Finalizar registro» exige un correo válido |
| Paso 2 | `SignUpState.Loading` | Spinner en el botón y campo bloqueado |
| Paso 2 | `SignUpState.Success` | Navega a Home limpiando el back stack; el borrador se borra |
| Paso 2 | `SignUpState.Error(message)` | Toast rojo 3 s (correo ya usado, validación, 401, sin red); el borrador se conserva |

El texto de los campos vive en el ViewModel como `mutableStateOf` (estado síncrono): un `StateFlow` recolectado llega un frame tarde y puede perder teclas al escribir rápido.

### 5.4 `home` — mapa, permisos y GPS

Home muestra un mapa de Google a pantalla completa con tu ubicación. Para llegar a ella hay tres piezas que viven en capas distintas: el **permiso** (presentación: necesita una Activity), la **ubicación** (datos: Play services) y el **estado de la pantalla** (el ViewModel los combina).

![Del satélite al mapa](docs/gif/gps-fused-location.gif)

| Capa | Archivos | Responsabilidad |
| --- | --- | --- |
| presentation | `HomeScreen` (`HomeRoute` + `HomeScreen`), `HomeViewModel`, `MapUiState`, `LocationPermission`, `NotificationPermission` | Mapa, panel inferior por estado, permisos, botones de menú, salir y «mi ubicación», toast de bienvenida |
| domain | `UserLocation`, `PushMessage`, `LocationError` + `LocationException`, `LocationRepository`, `LocationTracker`, `PushTokenRepository`, `ObserveLocationUseCase`, `RegisterPushTokenUseCase` (+ `LocationState`), `SignOutUseCase` | Contrato de ubicación sin Android: un `Flow<UserLocation>` y errores tipados |
| data | `location/LocationRepositoryImpl` | `callbackFlow` sobre `FusedLocationProviderClient`: última conocida, actualizaciones, tiempo límite y limpieza |
| data | `tracking/LocationTrackerImpl`, `tracking/LocationTrackingService`, `tracking/TrackingNotification` | Arranca y detiene el Foreground Service; el servicio observa `LocationRepository` y actualiza la notificación |
| data | `push/DeviceApi`, `push/PushTokenRepositoryImpl`, `push/TaxiMessagingService`, `push/PushNotifier`, `push/PushMessageMapper` | Token FCM → `PUT /passenger/device`; cada push → notificación con deeplink |
| DI | `HomeModule` | Provee `FusedLocationProviderClient`, `LocationManager`, `LocationRepository`, `LocationTracker` y los casos de uso |

```kotlin
// domain: el contrato no conoce Play services
interface LocationRepository {
    fun observeLocation(precise: Boolean): Flow<UserLocation>
}

// domain: el caso de uso convierte el stream en estados
operator fun invoke(precise: Boolean): Flow<LocationState> = flow {
    emit(LocationState.Loading)
    emitAll(repo.observeLocation(precise).map { LocationState.Success(it) })
}.catch { emit(LocationState.Error((it as? LocationException)?.error ?: LocationError.Unavailable)) }

// presentation: el ViewModel combina permiso + reintentos y expone un solo StateFlow
val mapUi: StateFlow<MapUiState> = combine(permission, attempt) { current, _ -> current }
    .flatMapLatest { it.toMapUi() }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(STOP_TIMEOUT_MS), MapUiState.Idle)
```

#### Permisos

![Permisos en tiempo de ejecución](docs/gif/gps-permissions.gif)

| Momento | Qué hace la app |
| --- | --- |
| `ON_RESUME` (`LifecycleResumeEffect`) | `currentLocationPermission()` lee FINE y COARSE con `checkSelfPermission` y llama a `vm.onPermissionChecked(...)` |
| Sin permiso | `MapUiState.Permission(blocked = false)`: panel «Activa tu ubicación» (racional) **antes** del diálogo |
| «Permitir ubicación» | `rememberLauncherForActivityResult(RequestMultiplePermissions())` con `ACCESS_FINE_LOCATION` + `ACCESS_COARSE_LOCATION` |
| Resultado | FINE → `Granted(precise = true)` · solo COARSE → `Granted(precise = false)` · nada → `Denied(blocked = !shouldShowRequestPermissionRationale(FINE))` |
| Bloqueado | Panel «Permiso de ubicación bloqueado» con «Abrir ajustes» (`ACTION_APPLICATION_DETAILS_SETTINGS`). Al volver, `ON_RESUME` lo detecta |

`onPermissionChecked` nunca «des-bloquea» un `Denied(blocked = true)` con una lectura del sistema: al volver del diálogo, `ON_RESUME` llega con «no concedido» y no debe borrar lo que dijo el launcher.

#### Ubicación

| Elemento | Valor |
| --- | --- |
| Cliente | `FusedLocationProviderClient` (combina GPS, Wi-Fi, antenas y sensores) |
| Prioridad | `PRIORITY_HIGH_ACCURACY` si el permiso es preciso; `PRIORITY_BALANCED_POWER_ACCURACY` si es aproximado |
| Frecuencia | Cada 5 s (mínimo 2 s) y solo si se movió 5 m o más |
| Primer valor rápido | `lastLocation` si tiene menos de 2 min |
| Sin fix | A los 15 s el flujo se cierra con `LocationError.Unavailable` |
| Ubicación apagada | `LocationManagerCompat.isLocationEnabled` → `LocationError.SettingsDisabled` |
| Permiso revocado en caliente | `SecurityException` → `LocationError.PermissionMissing` |
| Limpieza | `awaitClose { removeLocationUpdates(callback) }` |

![El GPS se apaga sin pantalla](docs/gif/gps-lifecycle.gif)

`collectAsStateWithLifecycle()` + `WhileSubscribed(5_000)` + `awaitClose` hacen que el GPS se encienda solo con Home visible y se apague 5 s después de ir a segundo plano (comprobado con `adb shell dumpsys location`).

![Precisa o aproximada](docs/gif/gps-precision.gif)

#### Estados de la pantalla

![MapUiState](docs/gif/gps-map-states.gif)

![Diseño: estados del mapa](docs/design/home-map-states.png)

| `MapUiState` | Qué ve el usuario | Acción |
| --- | --- | --- |
| `Idle` | Mapa en Lima y «Buscando tu ubicación…» con spinner | — (llega el primer fix) |
| `Permission(blocked = false)` | «Activa tu ubicación» | «Permitir ubicación» → diálogo del sistema |
| `Permission(blocked = true)` | «Permiso de ubicación bloqueado» | «Abrir ajustes» |
| `Success(location, precise)` | Solo el mapa: cámara animada al punto (zoom 16), marcador morado y círculo de precisión. El panel inferior se oculta (lo que va encima llega en las próximas clases) | Botón «mi ubicación» recentra |
| `Error(SettingsDisabled)` | «La ubicación del teléfono está apagada» | «Activar ubicación» (`ACTION_LOCATION_SOURCE_SETTINGS`); al volver se reintenta solo |
| `Error(Unavailable)` | «No pudimos encontrarte» | «Reintentar» (`attempt + 1`) |
| `Error(PermissionMissing)` | «Sin permiso de ubicación» | «Permitir ubicación» |

![Diseño: variantes](docs/design/home-map-variants.png)

Además: toast verde «Sesión iniciada correctamente» 3 s al llegar, botón de menú (arriba a la izquierda) y «Cerrar sesión» (arriba a la derecha), que borra tokens y la tabla `menu` y luego navega a «Generar OTP».

![Cerrar sesión](docs/gif/home-signout.gif)

En `@Preview`, `GoogleMap` no se dibuja: `HomeMap` usa `LocalInspectionMode` para pintar un mapa de ejemplo con `Canvas`. Hay un preview por estado (7 en total).

#### Ubicación en segundo plano (Foreground Service)

![El servicio vive mientras Home esté en la pila](docs/gif/gps-background-service.gif)

| Pieza | Qué hace |
| --- | --- |
| `LocationTracker` (domain) | Contrato `start(precise)` / `stop()`: el ViewModel no conoce `Service` ni `Intent` |
| `LocationTrackerImpl` (data) | `ContextCompat.startForegroundService(...)` y `stopService(...)` con el `@ApplicationContext` |
| `LocationTrackingService` (data, `@AndroidEntryPoint`) | `ServiceCompat.startForeground(..., FOREGROUND_SERVICE_TYPE_LOCATION)` y luego `repository.observeLocation(precise)`; `START_NOT_STICKY` |
| `TrackingNotification` (data) | Canal `location_tracking` de importancia baja; notificación *ongoing*, silenciosa, que abre la app. Texto: «Precisión ±12 m · 9:41» |
| `HomeViewModel` | `permission → precise → distinctUntilChanged()` enciende o reinicia el servicio; `Denied` u `onCleared()` lo detienen |
| `HomeRoute` | Android 13+: pide `POST_NOTIFICATIONS` una vez, cuando llega el primer `Success` |
| Manifest | `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`, `POST_NOTIFICATIONS` y `<service android:foregroundServiceType="location" android:stopWithTask="true">` |

| Situación | Servicio y notificación |
| --- | --- |
| Home con permiso de ubicación | Encendidos |
| App en segundo plano o pantalla bloqueada | Siguen: el mapa suelta su GPS a los 5 s, el servicio no |
| Abrir el menú | Siguen: Home queda en la pila y su ViewModel vive |
| Cerrar sesión | Se detienen: Home sale de la pila → `onCleared()` |
| Deslizar la app en Recientes | Se detienen: `stopWithTask="true"` |
| Permiso de notificaciones negado | El servicio sigue; la notificación solo se ve en el Administrador de tareas del sistema |

No hace falta `ACCESS_BACKGROUND_LOCATION`: el servicio arranca con la app en primer plano y el permiso «mientras la app está en uso» lo cubre.

![Diseño: notificación de ubicación](docs/design/home-service-notification.png)

![Diseño: cuándo sigue y cuándo se quita](docs/design/home-service-lifecycle.png)

#### Notificaciones push (FCM)

![Del backend al teléfono](docs/gif/push-fcm-flow.gif)

| Pieza | Qué hace |
| --- | --- |
| `PushTokenRepository` (domain) | `currentToken()`, `register(token)` y `delete()`: el dominio no conoce Firebase ni Retrofit |
| `RegisterPushTokenUseCase` (domain) | Solo con sesión: toma el token (el de `onNewToken` o el actual) y lo registra. Un error de red devuelve `false`, nunca rompe Home |
| `PushTokenRepositoryImpl` (data) | `FirebaseMessaging.token.await()` y `PUT passenger/device` con `safeCall`. Sin Firebase configurado, no hay token |
| `TaxiMessagingService` (data, `@AndroidEntryPoint`) | `onNewToken` → registra el token; `onMessageReceived` → `data.toPushMessage()` → `PushNotifier.show()` |
| `PushNotifier` (data) | Canal `trips` «Viajes y avisos» de importancia **alta** (suena y aparece arriba); `PendingIntent` a `MainActivity` con `EXTRA_DEEPLINK` |
| `MainActivity` (core) | `onCreate`/`onNewIntent` guardan el deeplink; al llegar a Home o Menú navega: `app-taxi://passenger/menu` → Menú, `…/home` → Home |
| `HomeViewModel` | `init { registerPushToken() }` |
| `SignOutUseCase` | `push.delete()` antes de borrar la sesión: el token viejo deja de recibir pushes |

El backend envía **mensajes de solo datos** (`data: {title, body, deeplink}`), así `onMessageReceived` se ejecuta con la app abierta, en segundo plano o cerrada, y la notificación siempre sale con el canal y el deeplink correctos. El permiso `POST_NOTIFICATIONS` ya se pide en Home (clase 02).

![Diseño: el push en el teléfono](docs/design/home-push.png)

![Diseño: canales y envío desde el backend](docs/design/home-push-channels.png)

### 5.5 `menu` — menú con caché local en Room

![Room como única fuente de la pantalla](docs/gif/menu-room-cache-first.gif)

| Capa | Archivos | Responsabilidad |
| --- | --- | --- |
| presentation | `MenuScreen` (`MenuRoute` + `MenuScreen`), `MenuViewModel` | Lista, skeleton, barra de actualización, toast de error y «Reintentar» |
| domain | `Menu`, `MenuRepository`, `ObserveMenuUseCase`, `RefreshMenuUseCase` | Observar el menú guardado y pedir su actualización |
| data | `local/MenuEntity`, `local/MenuDao`, `remote/MenuApi`, `remote/dto/MenuDto`, `MenuRepositoryImpl` | Tabla `menu`, consultas, llamada al backend y mapeos DTO → Entity → dominio |
| DI | `MenuModule` | Provee `MenuApi`, `MenuDao` (desde `AppDatabase`), `MenuRepository` y los casos de uso |

```kotlin
// domain: dos operaciones separadas
interface MenuRepository {
    fun observeMenu(): Flow<List<Menu>>   // siempre desde Room
    suspend fun refreshMenu()             // red → Room
}

// data: la red nunca llega directo a la pantalla
override fun observeMenu(): Flow<List<Menu>> =
    dao.observeAll().map { entities -> entities.map { it.toDomain() } }

override suspend fun refreshMenu() = safeCall {
    val updatedAt = now()
    val remote = api.getMenu()
    dao.replaceAll(remote.map { it.toEntity(updatedAt) })
}
```

![Diseño: Menú](docs/design/menu.png)

| Room (`menu`) | `RefreshMenuState` | Qué ve el usuario |
| --- | --- | --- |
| Vacío | `Loading` | Skeleton de 4 tarjetas |
| Con datos | `Loading` | La lista guardada al instante y una barra de progreso bajo el título |
| Con datos | `Success` | La lista actualizada (Room emitió después de `replaceAll`) |
| Con datos | `Error(message)` | La lista guardada y un toast rojo 3 s (sin red, 401, 5xx) |
| Vacío | `Error(message)` | «No pudimos mostrar el menú», el mensaje y el botón «Reintentar» |
| Vacío | `Success` | «No hay opciones disponibles» y «Reintentar» |

El backend envía un nombre lógico de ícono (`home`, `profile`, `history`, `support`) y `MenuScreen` lo traduce a un ícono de `material-icons-core`. «Pedir taxi» vuelve a Home y «Mi perfil» abre la pantalla de perfil; las demás opciones todavía no navegan.

### 5.6 `profile` — foto de perfil con Firebase Storage

![Elegir, autorizar, subir y guardar la foto](docs/gif/storage-photo-flow.gif)

| Capa | Archivos | Responsabilidad |
| --- | --- | --- |
| presentation | `ProfileScreen` (`ProfileRoute` + `ProfileScreen`), `ProfileViewModel` | Avatar (Coil o iniciales), anillo de progreso, Photo Picker, toasts |
| domain | `UploadEvent`, `ProfileRepository`, `PhotoStorage`, `ImageCompressor`, `GetProfileUseCase` (+ `ProfileState`), `ChangePhotoUseCase` (+ `PhotoState`) | El flujo completo sin Android ni Firebase |
| data | `remote/ProfileApi` (+ DTOs), `repository/ProfileRepositoryImpl`, `storage/BitmapImageCompressor`, `storage/FirebasePhotoStorage` | `GET me`, `PUT photo`, compresión con `ImageDecoder`, custom token + `putBytes` |
| DI | `ProfileModule` | Provee la API, el repositorio, el almacenamiento, el compresor y los casos de uso |

```kotlin
// domain/usecase/ChangePhotoUseCase.kt
operator fun invoke(uri: String): Flow<PhotoState> = flow {
    emit(PhotoState.Preparing)
    val image = compressor.compress(uri)
    emitAll(storage.upload(image).map { event ->
        when (event) {
            is UploadEvent.Progress -> PhotoState.Uploading(event.percent)
            is UploadEvent.Done -> PhotoState.Success(repo.savePhoto(event.url))
        }
    })
}.catch { emit(PhotoState.Error(it.toDomainException().message)) }
```

| Paso | Pieza | Detalle |
| --- | --- | --- |
| 1 | Photo Picker | `PickVisualMedia(ImageOnly)`: sin permisos de almacenamiento |
| 2 | `BitmapImageCompressor` | `ImageDecoder` reduce el lado mayor a 1080 px y guarda JPEG 85 (de ~4 MB a ~200 KB) |
| 3 | `POST passenger/storage-token` | El backend devuelve `{token, bucket, photoPath}` |
| 4 | `FirebaseAuth.signInWithCustomToken` | Firebase Auth solo se usa aquí, sin pantallas: el `uid` es el id del pasajero |
| 5 | `putBytes` + `addOnProgressListener` | `callbackFlow` emite `Progress(%)`; `awaitClose` cancela la subida si se sale de la pantalla |
| 6 | `downloadUrl` + `PUT passenger/photo` | El backend guarda la URL; la pantalla recibe el pasajero actualizado |

| `PhotoState` | Qué ve el usuario |
| --- | --- |
| `Preparing` | Anillo indeterminado sobre el avatar; botón bloqueado |
| `Uploading(p)` | Anillo con `p %` |
| `Success` | Foto nueva (Coil) y toast verde «Foto actualizada» 3 s |
| `Error(msg)` | Toast rojo 3 s; la foto anterior no cambia |

![Diseño: cambiar la foto](docs/design/profile-photo.png)

![Diseño: errores y lo que queda en Firebase](docs/design/profile-storage.png)

### 5.7 Animaciones

![Las animaciones de App Taxi](docs/gif/motion-app-examples.gif)

![Del estado al frame](docs/gif/motion-state-to-frame.gif)

| Dónde | Qué se ve | API | Archivo |
| --- | --- | --- | --- |
| Navegación | Avanzar entra por la derecha; volver regresa por la izquierda; desde el Splash, fundido | `NavHost(enterTransition, exitTransition, popEnterTransition, popExitTransition)` | `core/presentation/activity/MainActivity.kt` |
| Splash | El logo aparece con rebote | `Animatable` + `spring` + `graphicsLayer` | `features/splash/presentation/SplashScreen.kt` |
| Botón principal | Texto ↔ spinner | `AnimatedContent` | `commons/presentation/PrimaryButton.kt` |
| Toast | Entra y sale desde arriba | `AnimatedContent` | `commons/presentation/AppToast.kt` |
| Casillas OTP | El borde se oscurece y engrosa al escribir | `animateColorAsState`, `animateDpAsState` | `commons/presentation/OtpCodeInput.kt` |
| Validar OTP | Las casillas tiemblan con un código inválido; «Reenviar código» entra deslizando | `Animatable.shake()`, `AnimatedContent` | `features/signin/presentation/SignInValidateOtpScreen.kt` |
| Registro | La barra del paso actual se llena | `Animatable` + `drawBehind` | `features/signup/presentation/SignUpStepHeader.kt` |
| Home | Pulso «Buscando tu ubicación…»; el panel sale, el botón «centrar» crece y el círculo de precisión se agranda | `rememberInfiniteTransition`, `AnimatedVisibility`, `animateFloatAsState` | `features/home/presentation/HomeScreen.kt` |
| Menú | Skeleton pulsante ↔ lista con fundido; ítems en cascada (60 ms por posición) | `rememberInfiniteTransition`, `Crossfade`, `AnimatedVisibility` + `MutableTransitionState`, `animateItem()` | `features/menu/presentation/MenuScreen.kt` |
| Perfil | Cargando ↔ perfil con fundido; el avatar se encoge y oscurece al subir, el anillo avanza suave y la foto nueva entra con *crossfade* | `AnimatedContent`, `updateTransition`, `animateFloatAsState`, `crossfade` de Coil | `features/profile/presentation/ProfileScreen.kt` |

Reglas que sigue el código:

| Regla | Por qué |
| --- | --- |
| Los valores animados se leen en `graphicsLayer { }` o `drawBehind { }` | Solo se repite la fase de dibujo, no la recomposición |
| Las duraciones salen de `Motion.kt` | Un solo lugar para ajustar el ritmo de toda la app |
| Cada animación tiene `label` | Aparece con nombre en *Animation Preview* |
| El valor inicial usa `LocalInspectionMode` cuando la animación arranca sola | El `@Preview` estático muestra el estado final |
| Ningún ViewModel ni caso de uso conoce las animaciones | Son solo presentación; las pruebas JVM no cambian |

Guía paso a paso en el [README del módulo 5 · clase 01](../../clase-01/README.md); diagramas interactivos en [`diagrama-estado-a-frame.html`](../../clase-01/diagrama-estado-a-frame.html) y [`diagrama-animaciones-app.html`](../../clase-01/diagrama-animaciones-app.html).

### 5.8 Diseño adaptativo, accesibilidad, modo oscuro e idiomas

![Una pantalla, cinco contextos](docs/gif/adaptive-five-contexts.gif)

| Tema | Qué hace la app | API | Dónde |
| --- | --- | --- | --- |
| Ancho disponible | «Generar OTP» y «Mi perfil» pasan a **dos paneles** desde 600 dp; el panel de ubicación de Home flota abajo a la izquierda (máx. 420 dp) | `BoxWithConstraints` + `widthClassOf(maxWidth)` | `SignInGenerateOtpScreen`, `ProfileScreen`, `HomeScreen` |
| Formularios en pantallas anchas | El contenido no pasa de 560 dp y queda centrado | `Modifier.widthIn(max = CONTENT_MAX_WIDTH)` | `SignInValidateOtpScreen`, `SignUpStep1/2Screen`, `MenuScreen` |
| Poca altura (horizontal) | «Validar OTP» baja el margen superior de 88 a 24 dp bajo 480 dp de alto | `maxHeight < COMPACT_MAX_HEIGHT` | `SignInValidateOtpScreen` |
| Encabezados | TalkBack los anuncia y permite saltar entre ellos | `Modifier.semantics { heading() }` | Títulos de OTP, registro, menú, perfil y panel de Home |
| Descripciones | Íconos con significado tienen `contentDescription`; los decorativos, `null` | `contentDescription`, `semantics { contentDescription = … }` | Botones del mapa, «Volver», casillas OTP, logo y carga del Splash |
| Agrupar | «Correo, jorge@…» se lee de una vez; iniciales y barra de pasos se ocultan (duplican información) | `semantics(mergeDescendants = true)`, `clearAndSetSemantics { }` | `ProfileScreen`, `SignUpStepHeader` |
| Acciones y tamaño táctil | «Reenviar código» es un botón de 48 dp con la acción «reenviar el código» | `clickable(role = Role.Button, onClickLabel = …)` + `minimumInteractiveComponentSize()` | `SignInValidateOtpScreen` |
| Cambios de estado | El panel de Home anuncia «Buscando…» → «No pudimos encontrarte»; el toast ya era *live region* | `liveRegion = LiveRegionMode.Polite` | `HomeScreen`, `AppToast` |
| Progreso | La subida de foto se lee como «Subiendo foto, 45 %» | `progressBarRangeInfo` | `ProfileScreen` |
| Fuente grande | Botones, campos, casillas OTP e ítems del menú tienen altura mínima, no fija | `heightIn(min = …)` | `PrimaryButton`, `TextInputField`, `PhoneInputField`, `OtpCodeInput`, `MenuScreen` |
| Contraste | El placeholder pasó de `#9AA0A6` (2,6:1) a `onSurfaceVariant` `#6B6B6B` (5,3:1) | `MaterialTheme.colorScheme` | Campos de texto |
| Modo oscuro | Fondos, superficies y textos usan tokens; botones, Splash y toasts conservan la marca; el mapa sigue al sistema | `colorScheme.background/surface/onSurface/onSurfaceVariant/primary`, `ComposeMapColorScheme.FOLLOW_SYSTEM`, `values-night/themes.xml` | Todas las pantallas |
| Idiomas | Español por defecto e inglés; un plural («código de 4 dígitos») y un texto con negrita desde recursos | `stringResource`, `pluralStringResource`, `AnnotatedString.fromHtml` | `res/values*/strings.xml` de cada feature |
| Idioma por app | Android 13+ muestra «Idioma» en los ajustes de la app | `android:localeConfig="@xml/locales_config"` | `AndroidManifest.xml`, `res/xml/locales_config.xml` |

Las previews nuevas muestran cada contexto: `Horizontal` (800 × 360 dp), `Oscuro`, `Inglés` y `Fuente 200 %`. Todas envuelven la pantalla en `AndroidTheme { }`.

Límites: los mensajes que llegan del backend (errores, textos del menú) y los de `ErrorMapper` siguen en español, y `HeadersInterceptor` envía `Accept-Language: es`. Traducirlos es trabajo del backend.

Guía en el [README del módulo 5 · clase 02](../../clase-02/README.md); diagrama interactivo en [`diagrama-una-pantalla-cinco-contextos.html`](../../clase-02/diagrama-una-pantalla-cinco-contextos.html).

### 5.9 `trip` — viajes y ofertas en tiempo real

![Ofertas de viaje en tiempo real con Socket.IO](docs/gif/realtime-offers.gif)

El panel inferior de Home cambia según la etapa del viaje. El mapa dibuja la ruta (polyline de OSRM decodificada), el destino y, durante el viaje, al conductor con su rumbo.

| Etapa (`TripStage`) | Qué ve el pasajero | Qué la dispara |
| --- | --- | --- |
| `Idle` | «¿A dónde vas? Toca el mapa para elegir tu destino» | Inicio, viaje cancelado o calificado |
| `Quoting` → `Quoted` | Origen, destino, distancia, duración y tarifa sugerida con «Solicitar viaje» | Tocar el mapa (`onMapClick`) → `POST /trips/quote` |
| `Searching` | «Buscando conductores» y la lista de ofertas que va llegando, cada una con «Aceptar» | `POST /trips` → evento `trip:offer` |
| `OnTrip` | Estado (`ACCEPTED`, `ARRIVED`, `IN_PROGRESS`), conductor, vehículo y precio final; cancelar hasta que llega | `POST /trips/:id/offers/:offerId/accept` → eventos `trip:status` y `driver:location` |
| `Rating` | 1 a 5 estrellas (cada una un `RadioButton` para TalkBack) y comentario opcional | Evento `trip:status` con `COMPLETED` → `POST /trips/:id/rating` |

| Capa | Archivo | Responsabilidad |
| --- | --- | --- |
| core | `core/domain/realtime/RealtimeClient.kt` | Interfaz: `connection: StateFlow<RealtimeConnection>`, `connect()`, `disconnect()`, `on(event): Flow<String>` |
| core | `core/data/realtime/SocketIoRealtimeClient.kt` | Conecta a `${API_BASE_URL}realtime` con `auth = { token }`, reconexión automática; ante `unauthorized` renueva con `TokenRefresher` y reconecta; se desconecta solo cuando la sesión se borra |
| data | `TripApi`, `dto/TripDtos.kt` | Endpoints REST `/trips/*` |
| data | `TripEventParser` | JSON de `trip:offer`, `trip:status` y `driver:location` → `TripEvent`; ignora JSON inválido |
| data | `PolylineDecoder` | Polyline de Google (precisión 5) → `List<GeoPoint>` |
| data | `GeocoderAddressResolver` | Dirección legible del origen y del destino con `Geocoder` (API 33+ asíncrona), con límite de 3 s |
| data | `TripRepositoryImpl` | REST con `safeCall` y `events()` = `merge` de los tres eventos |
| domain | `QuoteTripUseCase`, `RequestTripUseCase`, `GetCurrentTripUseCase`, `AcceptOfferUseCase`, `CancelTripUseCase`, `RateTripUseCase`, `ObserveTripEventsUseCase` | Un caso de uso por acción; `ObserveTripEventsUseCase` conecta el socket y expone `connected()` |
| presentation | `TripViewModel`, `TripUiState` | Etapas, eventos idempotentes (sin ofertas repetidas ni de otro viaje) y `syncWithServer()` al iniciar y en cada reconexión |
| presentation | `TripPanel`, `TripMapLayer`, `TripFormat` | Panel inferior, capa del mapa (`Polyline`, `MarkerComposable`) y formatos `S/ 17.00`, `9.9 km`, `13 min` |

Guía en el [README de la clase](../README.md); diagrama interactivo en [`../diagrama-ofertas-en-tiempo-real.html`](../diagrama-ofertas-en-tiempo-real.html). El contrato completo de eventos está en el [README del backend](../backend-app-taxi/README.md).

---

## 6. Ejecutar, probar y mantener

### Arranque rápido

1. Levanta infra y backend ([`../infra-app-taxi`](../infra-app-taxi/README.md) y [`../backend-app-taxi`](../backend-app-taxi/README.md)). Sin credenciales del proveedor SMS, el backend escribe el código OTP en su log (`[DEV] OTP para +51…`).
2. Abre el proyecto en Android Studio (Gradle JDK = 17).
3. Ajusta la URL base en `app/build.gradle.kts` (debe terminar en `/`). Desde Android 17, una app con `targetSdk 37` no puede abrir conexiones a direcciones de red local (`10.0.2.2`, `192.168.x.x`) sin el permiso `ACCESS_LOCAL_NETWORK`: la conexión queda colgada hasta el timeout. En el emulador redirige el puerto por adb y usa el loopback:
   ```bash
   adb -s emulator-5554 reverse tcp:3001 tcp:3001
   ```
   ```kotlin
   buildConfigField("String", "API_BASE_URL", "\"http://127.0.0.1:3001/\"")
   ```
   En un dispositivo físico haz el mismo `adb reverse` por USB, o usa un túnel HTTPS (por ejemplo, Dev Tunnels, como el valor por defecto del proyecto).
4. Agrega tu API key de **Maps SDK for Android** en `local.properties` (no se versiona):
   ```properties
   MAPS_API_KEY=AIza...
   ```
   `app/build.gradle.kts` la lee y la pasa al manifest como `manifestPlaceholders["MAPS_API_KEY"]` (`com.google.android.geo.API_KEY`). Sin key, la app funciona y obtiene la ubicación, pero el mapa se ve gris.
5. Ejecuta `app`. HTTP en claro está permitido por `usesCleartextTraffic` y `network_security_config.xml` (solo desarrollo).
6. **Firebase (opcional):** crea un proyecto en Firebase Console, registra la app con el paquete `com.example.android`, descarga `google-services.json` y cópialo en `app/` (no se versiona). Activa **Storage** y publica `../backend-app-taxi/firebase/storage.rules`. Sin ese archivo la app compila y funciona igual, pero no recibe pushes ni sube fotos.
7. En el emulador, fija una posición con *Extended controls → Location* o `adb emu geo fix -77.03654 -12.09713` (longitud primero).

### Comandos y pruebas

![La pirámide de pruebas en App Taxi](docs/gif/testing-pyramid.gif)

Diagrama interactivo en [`diagrama-piramide-de-pruebas.html`](../../clase-03/diagrama-piramide-de-pruebas.html) y teoría en el [README del módulo 5 · clase 03](../../clase-03/README.md).

| Comando | Qué valida |
| --- | --- |
| `./gradlew assembleDebug` | Compila la app |
| `./gradlew testDebugUnitTest` | 105 pruebas JVM |
| `./gradlew connectedDebugAndroidTest` | 35 pruebas instrumentadas: Keystore, Room, SharedPreferences, DataStore, el Foreground Service, las notificaciones reales y las pantallas de inicio de sesión con Compose Test |
| `./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.android.features.signin.presentation.SignInGenerateOtpScreenTest` | Solo una clase de prueba |
| `./gradlew lintDebug` | Lint (`app/build/reports/lint-results-debug.html`) |

| Prueba | Tipo | Qué verifica |
| --- | --- | --- |
| `OtpGenerateUseCaseTest` | JVM | `Loading → Success`, prefijo `51`, errores de dominio y genéricos |
| `OtpValidateUseCaseTest` | JVM | Guarda tokens, `showRegister` según `status`, no guarda sesión si falla |
| `OtpValidateUseCaseMockTest` | JVM (MockK) | Lo mismo con mocks: `coEvery` programa el repositorio y `coVerify` comprueba que `saveTokens` se llama una vez, o ninguna si el código es inválido |
| `SignInViewModelTest` | JVM | `Loading → Success` (el `CompletableDeferred` deja ver el `Loading`), ignora un segundo pedido mientras carga, `clearGenerateState()` vuelve a `Idle` y un pasajero nuevo queda con registro pendiente |
| `SignInGenerateOtpScreenTest` | Compose UI | «Ingresar» se habilita solo con 9 dígitos, el clic envía el teléfono, el error se muestra, en `Loading` no se edita el campo y el título es encabezado |
| `SignInValidateOtpScreenTest` | Compose UI | Con el código vencido, «Validar» está deshabilitado y «Reenviar código» es un botón que llama a `onResend` |
| `SignInGenerateOtpRouteTest` | Integración (Compose) | `Route` + `SignInViewModel` + casos de uso reales con un repositorio falso: navega a validar con teléfono y vencimiento, o muestra el error 3 s (con `mainClock.autoAdvance = false`) y se queda |
| `AuthRepositoryImplTest` | JVM | DTO → dominio; 400, 422, 429, 404 y 500 → `DomainException`; `IOException`; la cancelación se relanza |
| `SessionStoreEncryptedPrefsTest` | Instrumentada | Cifrado real, sobrescritura, datos corruptos, bandera `registration_pending` |
| `TokenAuthenticatorTest` | JVM (MockWebServer) | 401 → refresh → reintento; cuatro 401 simultáneos hacen un solo refresh; refresh rechazado expira la sesión; error 5xx la conserva; no hay segundo reintento |
| `InterceptorsTest` | JVM (MockWebServer) | Bearer en rutas protegidas, nada en `/auth/*`, headers de idioma, versión e id de petición |
| `ErrorMapperTest` | JVM | 401 → `UnauthorizedException`, JSON inválido → `ServerException`, timeout |
| `SessionStoreDataStoreTest`, `SessionStoreDataStoreMigrationTest` | Instrumentada | Lo mismo sobre DataStore, y que una sesión guardada con SharedPreferences se lee tras migrar |
| `MenuRepositoryImplTest` | JVM | Lee de Room en orden, no llama a la red al observar, `refreshMenu` reemplaza la tabla, conserva la caché si falla, 401 y cancelación |
| `RefreshMenuUseCaseTest` | JVM | `Loading → Success`, errores de dominio y genéricos |
| `SignOutUseCaseTest` | JVM | Borra tokens y caché local |
| `ObserveLocationUseCaseTest` | JVM | `Loading → Success`, `SettingsDisabled` y error desconocido → `Unavailable`, prioridad pedida |
| `HomeViewModelTest` | JVM | Sin permiso → `Permission`; `Granted` → `Idle` → `Success`; el bloqueo no se pierde en `ON_RESUME`; `retry()` tras error; deja de escuchar el GPS 5 s después de perder la pantalla; arranca el servicio una sola vez, lo reinicia si cambia la precisión y lo detiene sin permiso |
| `TrackingTextTest` | JVM | Texto de la notificación: «Buscando tu ubicación…» y «Precisión ±12 m · 9:41» en la zona horaria dada |
| `LocationTrackerTest` | Instrumentada | `start()` publica la notificación *ongoing* del servicio y `stop()` la quita |
| `RegisterPushTokenUseCaseTest` | JVM | Sin sesión no registra; usa el token actual o el de `onNewToken`; sin Firebase o con error de red devuelve `false` |
| `PushMessageMapperTest` | JVM | `title`, `body` y `deeplink` del payload; sin deeplink → Home; sin título o cuerpo → se ignora |
| `PushNotifierTest` | Instrumentada | Publica en el canal `trips` de importancia alta, con título y `contentIntent` |
| `GetStartDestinationUseCaseTest` | JVM | Sin token → SignIn, registro pendiente → SignUp, resto → Home |
| `SignUpUseCaseTest`, `SignUpRulesTest`, `SignUpRepositoryImplTest` | JVM | Envía el borrador recortado, limpia al terminar, conserva el borrador si falla; reglas de nombres y correo; 422 → `ValidationException` |
| `ChangePhotoUseCaseTest` | JVM | `Preparing → Uploading(0, 50, 100) → Success`; si Storage o el backend fallan → `Error` y no guarda nada |
| `GetProfileUseCaseTest` | JVM | `Loading → Success`; error de red → `Error` con su mensaje |
| `ProfileViewModelTest` | JVM | Carga el perfil al abrir; tras subir, el perfil queda con la nueva URL y el toast se limpia |
| `BitmapImageCompressorTest` | Instrumentada | `ImageDecoder` real: 3000×2000 → 1080×720 en JPEG y más liviano |
| `MenuDaoTest` | Instrumentada | Room real en memoria: orden por `position`, `@Upsert`, `replaceAll`, `clearAllTables` |
| `SignUpDraftStorePrefsTest` | Instrumentada | SharedPreferences real: guardar por pasos, leer desde otra instancia, limpiar |
| `WidthClassTest` | JVM | 360 y 599 dp → `Compact`; 600, 800 y 839 dp → `Medium`; 840 y 1280 dp → `Expanded` |
| `TripViewModelTest` | JVM | Conecta el socket y sincroniza al iniciar; tocar el mapa cotiza; solicitar → `Searching`; las ofertas del socket se agregan sin repetir y solo las del viaje actual; aceptar → `OnTrip`; una oferta caída se quita con su error; el conductor se mueve y los estados avanzan hasta `Rating`; calificar recorta el comentario; `CANCELLED` vuelve al inicio; al reconectar recupera las ofertas perdidas; al abrir restaura un viaje en curso |
| `TripEventParserTest` | JVM | JSON reales de `trip:offer`, `trip:status` y `driver:location` → `TripEvent`; JSON inválido o evento desconocido → `null` |
| `PolylineDecoderTest` | JVM | Ejemplo oficial de Google, cadena vacía y punto incompleto |
| `OtpCodeInputSemanticsTest` | Instrumentada (Compose) | Las 4 casillas existen por su descripción («Dígito n de 4», leída de recursos) y al escribir en la primera el foco pasa a la segunda |

Los fakes están junto a cada feature: `features/signin/FakeAuth.kt` (`FakeAuthRepository`, `FakeSessionStore`), `features/menu/FakeMenu.kt` (`FakeMenuApi`, `FakeMenuDao`, `FakeMenuRepository`) , `features/signup/FakeSignUp.kt` (`FakeSignUpDraftStore`, `FakeSignUpRepository`), `features/home/FakeLocation.kt` (`FakeLocationRepository`, que cuenta suscriptores activos, y `FakeLocationTracker`, que registra `start`/`stop`), `features/home/FakePush.kt` (`FakePushTokenRepository`), `features/profile/FakeProfile.kt` (`FakeProfileRepository`, `FakePhotoStorage`, `FakeImageCompressor`) `features/trip/FakeTrip.kt` (`FakeTripRepository`, que expone sus eventos como `MutableSharedFlow`, y `FakeRealtimeClient`, que permite simular reconexiones) y `core/data/NetworkTestSupport.kt` (cliente de prueba contra MockWebServer). Las pruebas instrumentadas no ven `src/test`: `SignInGenerateOtpRouteTest` define sus propios dobles (`FakeGenerateRepository`, `NoSessionStore`).

### Ícono launcher

La app usa un **adaptive icon** vectorial (`minSdk 29`, siempre `mipmap-anydpi`): `res/mipmap-anydpi/ic_launcher.xml` y `ic_launcher_round.xml` combinan `res/values/ic_launcher_background.xml` (`#FFFFFF`) y `res/drawable/ic_launcher_foreground.xml` (letrero «TAXI», lienzo de 108 dp). En [`design-m05-c01.cvpn`](../../clase-01/design-m05-c01.cvpn), sección **«Launcher icon»**, hay dos filas (cuadrada y circular) con Background y Foreground exportables y un preview de ambos.

Para actualizarlo: exporta el **Foreground** en PNG con escala 4 (432 × 432 px) y en Android Studio usa *New → Image Asset → Launcher Icons (Adaptive and Legacy)* con ese PNG como **Foreground Layer** y el color del Background como **Background Layer**. Después desinstala la app del emulador (el launcher cachea el ícono).

### Troubleshooting

| Síntoma | Solución |
| --- | --- |
| `CLEARTEXT communication not permitted` | Revisa `usesCleartextTraffic` y `network_security_config.xml` |
| `Failed to connect to /10.0.2.2:3001` | Si es `SocketTimeoutException` en Android 17 o superior, es la protección de red local: usa `adb reverse` y `127.0.0.1` ([Arranque rápido](#arranque-rápido)). Si es `Connection refused`, el backend no está arriba o usa otro puerto (`APPLICATION_PORT`) |
| La app vuelve sola a «Generar OTP» con «Tu sesión expiró…» | El backend rechazó el refresh token (venció a los 30 días, cambió `JWT_REFRESH_SECRET` o el pasajero ya no existe). Inicia sesión otra vez |
| En Logcat aparece un `POST /auth/refresh` en medio de otra petición | Es el flujo normal: el access token venció y se renovó |
| `Cannot find implementation for AppDatabase` | Falta `ksp(libs.room.compiler)` o el plugin KSP |
| `Schema export directory was not provided` | Falta el bloque `room3 { schemaDirectory(...) }` o pon `exportSchema = false` |
| `Room cannot verify the data integrity… you've changed schema but forgot to update the version` | Cambiaste una entidad: sube `version` y agrega una migración (o desinstala la app en desarrollo) |
| Toast «Ya existe un código activo…» | Rate limit del backend (60 s): espera y reintenta |
| Toast «Superaste el número de intentos…» | 5 códigos incorrectos: pulsa «Reenviar código» cuando termine la cuenta |
| La cuenta regresiva muestra 00:00 de inmediato | El reloj del emulador y el del servidor no coinciden |
| `Failed to apply plugin 'org.jetbrains.kotlin.android'` | AGP 9 ya integra Kotlin: no declares ese plugin |
| Android Studio: «incompatible version (AGP x)» | Usa Android Studio 2026.1+ o una AGP que soporte tu IDE |
| Preview: `Expected an activity context for creating a HiltViewModelFactory` | Los `@Preview` llaman a `…Screen`, nunca a `…Route` |
| La app desaparece tras `connectedDebugAndroidTest` | La tarea la desinstala al terminar: `./gradlew installDebug` |
| El mapa se ve gris, pero las coordenadas aparecen | Falta `MAPS_API_KEY` en `local.properties`, la key no tiene habilitado *Maps SDK for Android* o está restringida a otro paquete/SHA-1 |
| «La ubicación del teléfono está apagada» en el emulador | `adb shell cmd location set-location-enabled true` o actívala en Ajustes |
| Se queda en «Buscando tu ubicación…» y a los 15 s «No pudimos encontrarte» | El emulador no tiene posición: `adb emu geo fix <lon> <lat>` |
| El diálogo de permisos ya no aparece | Se negó dos veces: estado bloqueado. Usa «Abrir ajustes» o `adb shell pm grant com.example.android android.permission.ACCESS_FINE_LOCATION` |
| El círculo de precisión es enorme (~1 km) | Solo se concedió COARSE (ubicación aproximada). Concede la precisa en Ajustes › Permisos › Ubicación |
| No aparece la notificación de ubicación | Android 13+: se negó `POST_NOTIFICATIONS`. Actívalas en Ajustes › Notificaciones o `adb shell pm grant com.example.android android.permission.POST_NOTIFICATIONS` |
| `ForegroundServiceStartNotAllowedException` en Logcat | Se intentó iniciar el servicio con la app en segundo plano (Android 12+). Solo se inicia desde Home visible |
| `SecurityException: Starting FGS with type location … requires permissions` | Android 14+: faltan `FOREGROUND_SERVICE_LOCATION` en el manifest o el permiso de ubicación en tiempo de ejecución |
| ¿El servicio sigue vivo? | `adb shell dumpsys activity services com.example.android` (busca `isForeground=true`) |
| No llega ningún push | Falta `app/google-services.json` (la app no inicializa Firebase), el backend no tiene `FIREBASE_*` (solo escribe `[DEV] Push…` en su log) o el pasajero no entró a Home con sesión (no registró su token) |
| Llega el push pero no se ve | Android 13+: notificaciones negadas, o el canal «Viajes y avisos» está apagado en Ajustes › Notificaciones |
| El push abre Home en vez del Menú | El `deeplink` no es `app-taxi://passenger/menu`, o la app estaba en «Generar OTP»: el deeplink espera a que haya sesión y se llegue a Home |
| El backend borra el token tras un envío | FCM lo marcó inválido (app reinstalada o sesión cerrada con `deleteToken`). Al volver a Home se registra uno nuevo |
| «La subida de fotos no está disponible en esta versión» | Falta `app/google-services.json`: la app no inicializa Firebase |
| «La subida de fotos no está disponible en este momento» | El backend no tiene `FIREBASE_*` y responde 503 en `storage-token` |
| «No tienes permiso para cambiar esta foto» | Storage rechazó la escritura: publica `storage.rules` y revisa que app y backend usen el mismo proyecto y bucket |
| Las animaciones no se ven o son instantáneas | *Opciones de desarrollador › Escala de animación* está en «Desactivada»; Compose la respeta. Ponla en 1× (o en 5× para verlas en cámara lenta) |
| En el `@Preview` estático no se ve una animación | Es normal: usa el modo interactivo o *Animation Preview* |
| La foto no aparece aunque se subió | Coil necesita red; revisa que `photoUrl` empiece con `https://firebasestorage.googleapis.com/` |
| Con la app en inglés algunos mensajes siguen en español | Vienen del backend (errores, textos del menú) o de `ErrorMapper`; ver 5.8 |
| No aparece «Idioma» en los ajustes de la app | Requiere Android 13+ y `android:localeConfig`; en versiones anteriores cambia el idioma del sistema |
| El modo oscuro no cambia una pantalla | Quedó un `Color(0x…)` en duro: usa `MaterialTheme.colorScheme.*`. En el `@Preview`, envuelve en `AndroidTheme { }` |
| La pantalla horizontal no cambia de diseño | El emulador tiene la rotación bloqueada: activa *Rotación automática* o usa un dispositivo *Resizable* |
| TalkBack lee «J S» o lee dos veces la misma información | Falta `clearAndSetSemantics { }` en el elemento decorativo o `mergeDescendants` en la fila |
