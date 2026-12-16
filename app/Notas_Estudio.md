# 3-20 Creando y configurando el proyecto #
Vamos ha hacerlo en compose  y en xml, crearemos dos botones uno para ir a xml y el otro pàra ir a compose. Trabajaremos
con las dos tecnologias a la vez.
Iniciaremos con un proyecto en xml, y le meteremos depues compose.

Vamos colocando dependencias.
Despues creamos el FireStorageApp y lo colocamos en le manifest.
Colocamos el buildFeatures para poder utilizar el binding, y el compose

````kotlin
  buildFeatures {
        viewBinding = true
        compose=true
    }
````
Ahora empezamos con los directorios.
Creamos la carpetas ui con las subcarpetas xml y compose.
Dentro de xml creamos list y upload. Dentro de upload creamos UploadXmlActivity y la preparamos.
Y cremos el viewModel, UploadXMlViewModel.
Creamos el proyecto en firebase y creamos el json y lo colocamos en el programa Android.
Colocamos el binding de los botones en MainActivity.

Ahora en el activity_main.xml.xml colocamos los botones.
Ahora colcamos dos colores en colors.xml, ya que cada tecnologia, xml-compose, tendra un color en particular.
Y tambien colocaremos en la pantalla un pequeño texto con un emoji, que salen pulsando la tecla win + ".".

Ahora vamos al MainActiviy.kt y vamos a implementar la pulsacion de los botones con el bindig.
Pero lo vamos a hacer de una manera diferente, primero en MainActivity:
````kotlin
 binding.btnNavigateToXml.setOnClickListener {
            startActivity(UploadXmlActivity.create(this))
        }
````
Entonces en UploadXmlActivity.kt:
````kotlin
class UploadXmlActivity : AppCompatActivity() {

    companion object {
        fun create(context: Context): Intent = Intent(context, UploadXmlActivity::class.java)
    }

````
Asi nos aseguaramos que la unica manera de acceder a la pantalla es atraves de la funcion Create. Si necesitaramos mas variables irian
despues de la variable del context.

# 4-20 Configurando el proyecto en Jetpack Compose #

Primero hay que explicar que dentro de un proyecto xml se puede llegar a trampear y colcocar compose.
Primero tenemos que implementar nuevas librerias y en el buildefeatures del build.gradle(app), tenemos que colcolar compose=true y el composeOptions
````kotlin
 buildFeatures {
        viewBinding = true
        compose=true
    }
    composeOptions{
        kotlinCompilerExtensionVersion="1.4.0"
    }
````
Ahora creamos un directorio nuevo en nuestra carpeta de compose llamado upload y dentro creamos una nueva clase llamada UploadComposeActivity.
Le colocamos el binding anunque no lo vamos a uitilizar mucho, y tambien colcamos el root:

````kotlin
class UploadComposeActivity : AppCompatActivity() {

    private lateinit var binding: ActivityUploadComposeBinding
    //Para poder entrar desde fuera
    companion object {
        fun create(context: Context): Intent = Intent(context, UploadComposeActivity::class.java)
    }
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityUploadComposeBinding.inflate(layoutInflater)

        enableEdgeToEdge()
        //enableEdgeToEdge, Forma equipo con el ViewCompat consiguiendo:
        //Ocupar el 100% de la pantalla, Hacer las barras del sistema transparentes y cumplir con pautas
        // de diseño modernas de Android
        setContentView(binding.root)

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }

        binding.composeView.setContent {//Todo lo que haya aqui podra ser compose

            UploadScreen()
        }


    }

````
Ahora vamos al xml y vamos a crear una unica vista:
````html
  <androidx.compose.ui.platform.ComposeView
        android:id="@+id/composeView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"

        />
````
Entonces accediendo con el binding al composeView,todo lo que haya aqui podra ser compose.

Ahora que ya lo tenemos todo montado, trabajaremos dentro de UploadScreen(), y en compose. 
Como puedes observar en el UploadComposeActivity, tambien hemos creado el companion object que contiene la funcion create.
Ahora simplemente en el mainActivity colocamos en el binding el click listener del boton
````kotlin
 binding.btnNavigateCompose.setOnClickListener {
            startActivity(
                UploadComposeActivity.create(
                    this
                )
            )
        }
````






