# 5-20 StorageService- Entendiendo Firebase Storage#

Conceptos basicos de storage.
Primero creamos la capa de data. Y creamos StorageService y bamos a crear las pruebas basicas.
Primero tenemos que crear un objeto Firebase.storage, y vamos a trabajar por referencias.
Esos nombres seran rutas mas nombres:
````kotlin
class StorageService @Inject constructor(private val storage: FirebaseStorage) {//Tenemos que inyectarnos esto con DaggerHilt

    fun basicExample() {
        Firebase.storage

        val reference = Firebase.storage.reference.child("ejemplo/test1.png")//Es la ruta
        //K nos devolveria cada una de las partes de la ruta
        reference.name // test1.png
        reference.path // ejemplo/test1.png
        reference.parent?.path // ejemplo
        reference.bucket //gs://fir-storage-14d1d.firebasestorage.app..Es la direccion de arriba en el firebase

        val reference2 = storage.reference.child("ejemplo/ejemplo2/ejemplo3/test2.png")//Una ruta anidada, una dentro de diferentes carpetas
        val reference3 =
            Firebase.storage.reference.child("ejemplo/").child("ejemplo2/").child("ejemplo3/")
                .child("test2.png")
    }
````
Para inyectarnos con DaggerHilt el FirebaseStorage:
````kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetWorkModule {

    @Singleton
    @Provides
    fun providesFirebaseStoreage(): FirebaseStorage = Firebase.storage//Cada vez que se llame devuelve un FirebaseStorage
}
````

Ahora con el StorageService completamente hecho, ya se puede inyectar.

UpladXmlViewModel:
````kotlin
@HiltViewModel
class UploadXMlViewModel @Inject constructor(private val storageService: StorageService): ViewModel() {
    fun uploadBasicImage(uri: Uri) {
        storageService.uploadBasicImage(uri)
    }
}


````

Ya podemos cargar fotos y recibir fotos y lo que nos parezca.

# 6- 20 Sacando y subiendo fotos de xml #

Vamos a mandar una foto. Tendremos que mandar una "uri", un identificador unico. Vamos a seleccionar una foto con la camara. 
Necesitamos un intentLauncher, entonces nos vamos al UploadXmlActivity creamos una variable intentCameraLauncher:
````kotlin
  private lateinit var uri: Uri
 private var intentCameraLauncher = registerForActivityResult(TakePicture()) {//activa camara
        if (it && uri.path?.isNotEmpty() == true) //comprobar la uri
            {
            uploadViewModel.uploadBasicImage(uri)
        }


    }

```` 
La uri no la inicializamos por que habra que se ira llenado con cada foto nueva que vayamos haciendo, es decir se ira creando una nueva en 
cada foto que vayamos haciendo. Tendremos que llamar a un metodo que vamos a crear llamado "generateUri". Pero desde Android 13 la forma
de recuperar las fotos a cambiado. Aris nos va a mostrar como se hace para versiones viejas y versiones nuevas de Android.
Vamos a crear un provider para que no tengamos ningun problema en ninguna version. 
Un provider es un componente que nos permite compartir informacion con diferentes componentes.
Vamos al AndroidMAnifest, vamos a crear el provider:
````html
 <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="com.jozeluindev.firebaseStorage.provider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/path_provider" />
        </provider>
````
Y tenemos que crear el path_provider.xml, que estara en la carpetar res/xml/path_provider.xml:
````html
<?xml version="1.0" encoding="utf-8"?>
<Paths>
    <external-cache-path
        name="my_image"
        path="/" />

</Paths>
````
Esta es la ruta del cache externo, para las uris.

Ahora ya volvemos a al UploadXmlActivity:
````kotlin
  private fun generateUri() {
        uri = FileProvider.getUriForFile(
            java.util.Objects.requireNonNull(this),
            "com.jozeluindev.firebaseStorage.provider",
            createFile()

        )
    }

````
tenemos que crear otra funcion llamada createFile, que es basicamente para ir cambiando de nombre del archivo temporal:
````kotlin
 private fun createFile(): File {
        val name: String = SimpleDateFormat("yyyyMMdd_hhmmss").format(Date()) + "image" //Nos ayudamos con la fecha y la hora con los segundo creamos un string
        return File.createTempFile(name, ".jpg", externalCacheDir)
    }

````
Pero todo estos pasos se tienen que ejecutar en un orden, para ello creamos otra funcion que lo organize:
````kotlin
   private fun takePhoto() {
    generateUri()
    intentCameraLauncher.launch(uri)
}


````
Ahora solo falta capturar un boton para que llame a takePhoto().

Ahora vamos al activity_upload_xml.xml y vamos a colocar un boton para sacar photos, lo haremos con un FhabButton.
````kotlin
    private fun initListeners() {
        binding.fabImage.setOnClickListener { takePhoto() }
    }
````
Ahora tenemos que crear la funcion uploadBasicImage(uri), en el UpLoadXmlViewModel.
No necesitamos x ahora ni currotinas. Desde alli lo que hacemos es llamar a otra funcion del StorageService
````kotlin
@HiltViewModel
class UploadXMlViewModel @Inject constructor(private val storageService: StorageService): ViewModel() {
    fun uploadBasicImage(uri: Uri) {
        storageService.uploadBasicImage(uri)
    }
}
````
Creamos la funcion uploadBasicImage en el storageService, alli necesitaremos una referencia que sera donde guardamos la informacion.
 ````kotlin
    fun uploadBasicImage(uri: Uri) {
    val reference = storage.reference.child(uri.lastPathSegment.orEmpty())
    reference.putFile(uri)
}
 ````
Intentamos probar, y nos da fallo de Hilt. Cambiamos la version de kotlin a una mas antigua, y colocamos el jvmToolchain.
Y entonces funciona, y nos da un nuevo error al tomar la foto. 
Vamos al buidGradle generico y colocamos el google services y en el otro buildgradle. Pero nos da otro error.
Nos da otro error por que nos falta una parte del nombre, eso arriba ya lo he puesto
````kotlin
val reference = storage.reference.child(uri.lastPathSegment.orEmpty())//Esto esta bien
````
