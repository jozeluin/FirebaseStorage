# 10 -20  Leyendo datos de storage #
Vamos a leer de Firebase. Vamos a StorageService y vamos a crear la funcion dowloadBasicImage(). Lo primero es que tenemos que buscar
la referencia que queremos. Necesitaremos el UserId
````kotlin
    suspend fun  dowloadBasicImage():Uri{
    //   val reference=storage.reference.child("$userId/profile.png") //Ejemplo para bajar foto perfil
    val reference=storage.reference.child("ejemplo/test1.png")
//Lo siguiente es para traquear lo que ocurre
    reference.downloadUrl.addOnSuccessListener { Log.i("jozeluin","sucess")}.addOnFailureListener {Log.i("jozeluin","fail")}

    return reference.downloadUrl.await()


}
````
Esto es un ejemplo. 
El "ejemplo" es una carpeta.