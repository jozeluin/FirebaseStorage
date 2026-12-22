# 7 - 20 Sacando y subiendo fotos Compose #
Empezamos dentro de la funcion UpLoadScreen(), en UploadComposeActivity, que es la funcion donde podremos colocar compose.
Alli primero copiamos la  variable intenCameraLauncher del anterior UploadXmlActivity, le quitamos el private. Tenemos tambien que inutilizar
por ahora lo relaccionado con la variable uri por que no la tenemos. Otro cambio es que acausa de la recomposicion que ocurre en compose
tenemos que cambiar el "registerForActivityResult" por un rememberLauncherForActivityResult.
Ahora vamos a adaptar el uri tambien con un remember.
````kotlin
  @Composable
    fun UploadScreen() {
        val uploadViewModel: UploadComposeViewModel by viewModels()


        var uri: Uri? by remember {mutableStateOf(null)}

        val intentCameraLauncher = rememberLauncherForActivityResult(TakePicture()) {
            if (it && uri?.path?.isNotEmpty() == true) //
            {
                uploadViewModel.uploadBasicImage(uri!!)
            }

        }

        Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center){
            FloatingActionButton(onClick = {
                            uri=generateUri()
                            intentCameraLauncher.launch(uri)
            }, backgroundColor = colorResource(id = R.color.green) ) {
                Icon(painter = painterResource(id = R.drawable.ic_camera), contentDescription = null, tint = Color.White)
            }
        }
````
Ahora traspaseremos y modificaremos las otras dos funciones, generateUri() y createFile(). En generateUri como podemos utilizar la variable "uri",
lo que haremos es retornar todo lo que contiene, que es un File.
````kotlin
     private fun generateUri(): Uri {
    return  FileProvider.getUriForFile(
        java.util.Objects.requireNonNull(this),
        "com.jozeluindev.firebaseStorage.provider",
        createFile()

    )
}

private fun createFile(): File {
    val name: String = SimpleDateFormat("yyyyMMdd_hhmmss").format(Date()) + "image"
    return File.createTempFile(name, ".jpg", externalCacheDir)
}

````
Creamos ahora el viewModel de compose. Alli dentro creamos el metodo el mismo metodo del xml, el uploadBasicImage. Sera igual.
Ahora solo queda inyectar el viewmodel.
````kotlin
val uploadViewModel: UploadComposeViewModel by viewModels()
````
Tenemos que darle seguridad al sistema, por que sino se queja, de que el uri no sea nulo, por eso colocamos "uri!!".
Probamos, y al tomar la foto crasea. Y el problema es que se habia olvidado en el UploadComposeActivity el @AndroidEntriPoint, y funciona