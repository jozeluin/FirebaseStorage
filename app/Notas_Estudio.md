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