# Introducción

SQLite es una base de datos relacional de código abierto ampliamente utilizada en aplicaciones móviles y de escritorio debido a su ligereza, eficiencia y facilidad de integración. En el caso específico de Android, SQLite se ha convertido en la base de datos predeterminada para almacenar y gestionar datos de aplicaciones. Esto se debe a que Android incluye una API nativa que permite interactuar con SQLite sin la necesidad de utilizar librerías externas.

La conexión a base de datos con SQLite y Android es un aspecto esencial en el desarrollo de aplicaciones, ya que permite almacenar, recuperar y gestionar datos localmente en el dispositivo del usuario. Esta funcionalidad es de vital importancia para numerosas aplicaciones que necesitan almacenar información, como listas de tareas, preferencias del usuario, registros de actividad, contenido sin conexión, entre otros.

Existen varias razones por las cuales es importante la conexión a base de datos con SQLite en el contexto de desarrollo de aplicaciones Android:

* Almacenamiento local: Las aplicaciones necesitan almacenar datos localmente para que los usuarios puedan acceder a ellos incluso sin conexión a Internet. SQLite proporciona una forma sencilla y eficiente de lograr esto, ya que es una base de datos incorporada que no requiere configuraciones adicionales ni servidores externos.

* Rendimiento: SQLite es conocido por su rapidez y eficiencia, lo que lo convierte en una opción ideal para dispositivos móviles con recursos limitados. El acceso a datos almacenados localmente es mucho más rápido que la recuperación de información desde la web o servidores remotos.

* Portabilidad: Al utilizar SQLite como base de datos local, las aplicaciones se vuelven más portátiles. Esto significa que los datos y la lógica de la aplicación están encapsulados en el propio dispositivo del usuario, lo que facilita la transferencia de la aplicación entre diferentes dispositivos y evita depender de una conexión continua a un servidor externo.

* Seguridad: Al almacenar datos sensibles o confidenciales en el dispositivo del usuario, se reduce la exposición a posibles vulnerabilidades de seguridad asociadas con la comunicación con servidores remotos. SQLite también admite encriptación, lo que proporciona una capa adicional de seguridad en caso de que sea necesario.

* Facilidad de uso: Android proporciona una API nativa para interactuar con SQLite, lo que facilita el desarrollo y la gestión de la base de datos en la aplicación. Esto permite a los desarrolladores centrarse en la lógica de la aplicación en lugar de dedicar tiempo a implementar una solución de almacenamiento compleja.

## Indicaciones 

Siga las siguientes instrucciones para lograr exitosamente la conexión a base datos.

### 1. Deberá crear un proyecto  en Android Studio mediante la plantilla "Empty" usando lenguaje Java.

### 2.Agregando el Botón y centrando

En el documento Activity main.xml deberá agergar la configuración del botón
![image](https://github.com/SoftwareUcompensar/M-vilesNativas/assets/138696173/cfa3018c-9bda-49d2-b2b0-1c7c4b5c5b27)

`



    <?xml version="1.0" encoding="utf-8"?>
    <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" 
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/btnCrear"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Crear Base"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"


        />
    
    </androidx.constraintlayout.widget.ConstraintLayout>
`



* La primera línea especifica la versión XML utilizada y la codificación de caracteres.

* <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android" xmlns:app="http://schemas.android.com/apk/res-auto" xmlns:tools="http://schemas.android.com/tools": Aquí se define el ConstraintLayout y se agregan los atributos de los espacios de nombres utilizados en el archivo. El espacio de nombres android es necesario para las definiciones de atributos estándar de Android, app se utiliza para atributos específicos de la biblioteca de soporte, y tools proporciona herramientas de ayuda para el diseño y vista previa del diseño en el entorno de desarrollo.

* android:layout_width="match_parent" android:layout_height="match_parent": Estos dos atributos especifican el ancho y alto del ConstraintLayout, que en este caso se establecen en "match_parent", lo que indica que el diseño debe ocupar todo el espacio disponible en el padre (en este caso, el padre es el contenedor principal de la actividad).

* tools:context=".MainActivity": Este atributo especifica el contexto de la actividad que utilizará este diseño. En este caso, el contexto se establece como "MainActivity", lo que significa que este archivo de diseño se inflará y se mostrará en la actividad principal de la aplicación.

* <Button ... />: Esta sección define un elemento de botón (Button) en el diseño. El botón tiene los siguientes atributos:

* android:id="@+id/btnCrear": Define el identificador único del botón como "btnCrear". Este identificador se utilizará para acceder al botón desde el código Java o Kotlin.

* android:layout_width="wrap_content": Establece el ancho del botón para que se ajuste al tamaño del contenido que contiene (en este caso, el texto "Crear Base").

* android:layout_height="wrap_content": Establece la altura del botón para que también se ajuste al tamaño del contenido (texto).

* android:text="Crear Base": Establece el texto que se mostrará en el botón, en este caso, "Crear Base".

* app:layout_constraintBottom_toBottomOf="parent": Establece una restricción de diseño que ancla el borde inferior del botón al borde inferior del ConstraintLayout, asegurando que el botón esté colocado en la parte inferior del diseño.

* app:layout_constraintLeft_toLeftOf="parent": Establece una restricción de diseño que ancla el borde izquierdo del botón al borde izquierdo del ConstraintLayout, asegurando que el botón esté colocado a la izquierda del diseño.

* app:layout_constraintRight_toRightOf="parent": Establece una restricción de diseño que ancla el borde derecho del botón al borde derecho del ConstraintLayout, asegurando que el botón esté colocado a la derecha del diseño.

* app:layout_constraintTop_toTopOf="parent": Establece una restricción de diseño que ancla el borde superior del botón al borde superior del ConstraintLayout, asegurando que el botón esté colocado en la parte superior del diseño.


## 2.Definiendo lógica de programación del btnCrear​

Incluir el siguiente código en el archivo MainActivity.java
![image](https://github.com/SoftwareUcompensar/M-vilesNativas/assets/138696173/c646d332-8bad-4029-b0cf-638cdb7e5f5c)


`



    public class MainActivity extends AppCompatActivity {


        Button btnCrear;

        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);


            btnCrear = findViewById(R.id.btnCrear);

            // Asignar un listener al botón "btnCrear"
            btnCrear.setOnClickListener(v -> {

            });
        }
    }
`
* Imports: Se importan las clases necesarias para la funcionalidad de la actividad. En este caso, se importan las clases relacionadas con las actividades de Android y también algunas clases relacionadas con la manipulación de bases de datos SQLite.

* Declaración de variables: Se declara una variable llamada "btnCrear" de tipo Button. Esta variable se utilizará para referenciar al botón que se encuentra en el diseño de la actividad.

* onCreate(): Este método se ejecuta cuando la actividad es creada. Es un punto de entrada importante para la lógica de inicialización y diseño de la interfaz de usuario. Se sobreescribe el método onCreate() para realizar tareas específicas.

* super.onCreate(savedInstanceState): Esta línea llama al método onCreate() de la clase padre (AppCompatActivity) para realizar las operaciones de inicialización necesarias para la actividad.

* setContentView(R.layout.activity_main): Este método establece el diseño de la actividad que se inflará y mostrará en la pantalla. En este caso, el diseño se define en el archivo "activity_main.xml".

* btnCrear = findViewById(R.id.btnCrear): Esta línea encuentra el botón "btnCrear" por su identificador único "R.id.btnCrear" en el diseño "activity_main.xml" y lo asigna a la variable "btnCrear". Después de esta línea, la variable "btnCrear" estará lista para responder a eventos como clics.

* btnCrear.setOnClickListener(v -> { }): Aquí se establece un listener (escucha) para el botón "btnCrear". Un listener es una clase que "escucha" eventos en un componente (en este caso, un botón) y realiza acciones cuando ocurren esos eventos. En el código proporcionado, el listener es una expresión lambda (usando la sintaxis de Java 8) que no tiene una implementación definida entre las llaves "{}". Es decir, cuando el botón "btnCrear" sea presionado, no se realizará ninguna acción específica dentro de este bloque de código.


## 3.Crear un paquete y archivo nuevo nuevo

Se deberá agregar un paquete y archivo Java nuevo el paquete se llamrá "db" y el archivo "DBHelper"
![image](https://github.com/SoftwareUcompensar/M-vilesNativas/assets/138696173/4369d283-af3a-41d7-8b04-6424347f1425)

`

      
    public class DBHelper extends SQLiteOpenHelper {

    private static final int DATABASE_VERSION = 1;
    private static final String DATABASE_NOMBRE = "agenda.db";
    public static final String TABLE_CONTACTOS = "t_contactos";

    public DBHelper(@Nullable Context context) {
        super(context, DATABASE_NOMBRE, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase sqLiteDatabase) {
        // Crear la tabla "t_contactos" con columnas: id, nombre, telefono y correo_electronico
        sqLiteDatabase.execSQL("CREATE TABLE " + TABLE_CONTACTOS + "(" +
                " id INTEGER PRIMARY KEY AUTOINCREMENT," +
                "nombre TEXT NOT NULL," +
                "telefono TEXT NOT NULL," +
                "correo_electronico TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase sqLiteDatabase, int oldVersion, int newVersion) {
        // Eliminar la tabla "t_contactos" si ya existe
        sqLiteDatabase.execSQL("DROP TABLE " + TABLE_CONTACTOS);
        // Llamar al método onCreate() para crear una nueva versión de la tabla "t_contactos"
        onCreate(sqLiteDatabase);
    }
    }


`

private static final int DATABASE_VERSION = 1;: Esta variable constante indica la versión de la base de datos. Se utiliza para controlar las actualizaciones de la base de datos en futuras versiones de la aplicación. Si se realiza algún cambio en la estructura de la base de datos, se debe incrementar esta versión.

private static final String DATABASE_NOMBRE = "agenda.db";: Esta variable constante define el nombre de la base de datos. En este caso, la base de datos se llamará "agenda.db".

public static final String TABLE_CONTACTOS = "t_contactos";: Esta variable constante define el nombre de la tabla que se creará en la base de datos. La tabla se llamará "t_contactos".

public DBHelper(@Nullable Context context): Este es el constructor de la clase DBHelper. Recibe un parámetro de tipo Context, que generalmente es el contexto de la actividad o servicio que llama al constructor. El constructor invoca al constructor de la superclase SQLiteOpenHelper, pasando el nombre de la base de datos, la versión y un parámetro nulo para el cursor factory.

@Override: Estos anotaciones indican que los métodos que siguen son anulaciones de métodos de la clase padre SQLiteOpenHelper.

public void onCreate(SQLiteDatabase sqLiteDatabase): Este método se ejecuta cuando la base de datos se crea por primera vez. Aquí se define el esquema de la base de datos, es decir, las tablas y columnas que se crearán. En este caso, se crea una tabla llamada "t_contactos" con las columnas "id", "nombre", "telefono" y "correo_electronico".

sqLiteDatabase.execSQL(...): Este método se utiliza para ejecutar comandos SQL en la base de datos. En el método onCreate, se utiliza para crear la tabla con el comando SQL correspondiente.

public void onUpgrade(SQLiteDatabase sqLiteDatabase, int oldVersion, int newVersion): Este método se ejecuta cuando se detecta que la versión de la base de datos actual es menor que la versión indicada en DATABASE_VERSION. En este caso, se utiliza para manejar la actualización de la base de datos. En el método onUpgrade, primero se elimina la tabla "t_contactos" utilizando el comando SQL DROP TABLE, y luego se llama al método onCreate(sqLiteDatabase) para crear una nueva versión de la tabla.


