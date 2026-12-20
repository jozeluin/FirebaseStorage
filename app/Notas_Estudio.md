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
