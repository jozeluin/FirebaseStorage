# 9 -20  Subiendo imágenes de la galería, compose #
Vamos al uploadComposeActivity. Primero tenemos que hacer el intent:
````kotlin
val intentCameraLauncher = rememberLauncherForActivityResult(TakePicture()) {
            if (it && uri?.path?.isNotEmpty() == true) //
            {
                uploadViewModel.uploadBasicImage(uri!!)
            }

        }
````
Ahora tenemos que crear el dialog:
````kotlin
var showImageDialog: Boolean by remember { mutableStateOf(false) }
````
Ahora cuaando se puelse el floating button en vez de ejecutar lo de antes, se coloca
esta variable a true:
````kotlin
   Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            FloatingActionButton(onClick = {
//                uri = generateUri()
//                intentCameraLauncher.launch(uri)
                showImageDialog = true
````
Ahora preparamos el dialog:
````kotlin
 if (showImageDialog) {
            Dialog(onDismissRequest = { showImageDialog = false }) {
                Card(shape = RoundedCornerShape(12), elevation = 12.dp) {
                    Column(modifier = Modifier.padding(24.dp)) {
                        OutlinedButton(
                            onClick = {
                                uri = generateUri()
                                intentCameraLauncher.launch(uri)
                                showImageDialog = false
                            },
                            modifier = Modifier
                                .fillMaxWidth()
                                .padding(8.dp)
                                .align(CenterHorizontally),
                            border = BorderStroke(2.dp,colorResource(id = R.color.green)),
                            shape = RoundedCornerShape(42)
                        ) {
                            Text(text = "Camera",color= colorResource(id = R.color.green))//acceder a los recursos de xml desde compose


                        }
                        Spacer(modifier = Modifier.height(8.dp))
                        OutlinedButton(
                            onClick = {
                                intentGalleryLauncher.launch("image/*")//coger image de todos los formatos
                                showImageDialog = false
                            },
                            modifier = Modifier
                                .fillMaxWidth()
                                .padding(8.dp)
                                .align(CenterHorizontally),
                            border = BorderStroke(2.dp,colorResource(id = R.color.green)),
                            shape = RoundedCornerShape(42)
                        ) {
                            Text(text = "From Gallery",color= colorResource(id = R.color.green))


                        }

                    }

                }

            }
        }
````
Como vemos vamos creando los botones.
Pero hay un error al copiar y al pergar la variable intentGalleryLauncher del Xml, poniamos uri y era "it". Y va bien hemos seleccionado una foto
de la galeria y lo hemos trasladado a firebase.