# Codigo Java
## Clase Persona (Clase Base)

```java
public class Persona {
    private int identificador;
    private String nombre;
    private int identificadorGenero; // 0 para 'm', 1 para 'f'

    // Constructor
    public Persona(int identificador, String nombre, int identificadorGenero) {
        this.identificador = identificador;
        this.nombre = nombre;
        this.identificadorGenero = identificadorGenero;
    }

    // Getters (necesarios para acceder a los atributos desde fuera)
    public int getIdentificador() {
        return identificador;
    }

    public String getNombre() {
        return nombre;
    }

    public int getIdentificadorGenero() {
        return identificadorGenero;
    }
}

## 2. Clase Estudiante (Clase Hija)

```java
// Estudiante hereda de Persona
public class Estudiante extends Persona {

    // Arreglo para guardar las 3 notas: [Nota Mat. 1, Nota Mat. 2, Nota Mat. 3]
    // Usaremos el índice 0 para ID 1 (Química), índice 1 para ID 2 (Idiomas), etc.
    private double[] notas;

    // Constructor: llama al constructor de la clase padre (super)
    public Estudiante(int identificador, String nombre, int identificadorGenero, double[] notas) {
        super(identificador, nombre, identificadorGenero);
        this.notas = notas;
    }

    // Getter para las notas
    public double[] getNotas() {
        return notas;
    }

    /**
     * Método para obtener la calificación de una nota específica.
     * Este método es crucial para responder a las preguntas 2 y 3.
     */
    public static String obtenerCalificacion(double nota) {
        // [0 - 1] -> Deficiente
        if (nota >= 0.0 && nota <= 1.0) {
            return "Deficiente";
        }
        // (1 - 2.5] -> Insuficiente
        else if (nota > 1.0 && nota <= 2.5) {
            return "Insuficiente";
        }
        // (2.5 - 3.5] -> Regular
        else if (nota > 2.5 && nota <= 3.5) {
            return "Regular";
        }
        // (3.5 - 4.5] -> Sobresaliente
        else if (nota > 3.5 && nota <= 4.5) {
            return "Sobresaliente";
        }
        // (4.5 - 5] -> Excelente
        else if (nota > 4.5 && nota <= 5.0) {
            return "Excelente";
        }
        return "Nota Inválida";
    }

    /**
     * Verifica si una nota es reprobatoria (Deficiente o Insuficiente).
     */
    public static boolean esReprobada(double nota) {
        String calificacion = obtenerCalificacion(nota);
        return calificacion.equals("Deficiente") || calificacion.equals("Insuficiente");
    }
}


	