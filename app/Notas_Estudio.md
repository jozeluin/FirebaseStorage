# 8-20  Subiendo imágenes de la galería XML #
Ahora vamos a subir fotos de la galeria u otro fichero.
Creamos en el UploadXmlActivity un intent para abrir la galeria:
````kotlin
private var intentGalleryLauncher = registerForActivityResult(GetContent()) { uri ->
        uri?.let{//si no es nula se hara lo siguiente
              
        }

    }
````
Despues que eligamos xml, no sale el boton de la camara, lo que vamos hacer es que salga un dialogo con dos opciones.
Foto o archivo/galeria.
Ahora en el initListeners, el fab boton ya no va a llamar takePhoto, va a llamar a showImageDialog().
Ahora despues lo que tenemos que crear es ese dialogo xml. Crearemos el dialog_image_selector.xml.
Y volvemos al showImageDialog:
````kotlin
   fun showImageDialog() { 
       //Preparamos el bindig
        val dialogBinding=DialogImageSelectorBinding.inflate(layoutInflater)
    //Creamos el alertDialog
        val dialog= AlertDialog.Builder(this).apply {

            setView(dialogBinding.root)//le pasamos el binding.root, ahora tiene inyectado el bindig
        }.create()
    //Configuracion de botones
        dialogBinding.btnTakePhoto.setOnClickListener {
            takePhoto()
            dialog.dismiss()//para quitar dialogo
        }
        dialogBinding.btnGallery.setOnClickListener {
            getImageFromGallery()
            dialog.dismiss()
        }
    //Configuracion del dialogo, para que no se vea las esquinas del dialogo dentro del cardview
        dialog.window?.setBackgroundDrawableResource(android.R.color.transparent)
        dialog.show()

    }
````
Dentro del getImageFromGallery():
````kotlin
fun getImageFromGallery() {
       intentGalleryLauncher.launch("image/*")//le decimos que tipo de archivos queremos
    }
````
y por ahora funciona, pero seleccionamos foto y no hacemos nada mas, es hora de volver al intentGalleryLaucher:
````kotlin
private var intentGalleryLauncher = registerForActivityResult(GetContent()) { uri ->
        uri?.let{//si no es nula se hara lo siguiente
                uploadViewModel.uploadBasicImage(it)
        }

    }
````
y asi pasamos lo que seleccionamos al uploadBasicImage, y ya lo hemos conseguido la foto aparece en firebase.