import java.util.Scanner;

public class PromedioAlumno {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Definir materias y calificaciones
        String[] materias = {"Matemáticas", "Ciencias", "Linguística"};
        double[][] calificaciones = new double[3][3];

        // Ingresar calificaciones
        for (int i = 0; i < 3; i++) {
            System.out.println("Ingrese calificaciones de " + materias[i] + ":");
            for (int j = 0; j < 3; j++) {
                System.out.print("Calificación " + (j + 1) + ": ");
                calificaciones[i][j] = scanner.nextDouble();
            }
        }

        // Calcular promedios
        double[] promediosMaterias = new double[3];
        for (int i = 0; i < 3; i++) {
            double suma = 0;
            for (int j = 0; j < 3; j++) {
                suma += calificaciones[i][j];
            }
            promediosMaterias[i] = suma / 3;
        }

        // Calcular promedio general
        double promedioGeneral = 0;
        for (int i = 0; i < 3; i++) {
            promedioGeneral += promediosMaterias[i];
        }
        promedioGeneral /= 3;

        // Imprimir resultados
        System.out.println("Promedios por materia:");
        for (int i = 0; i < 3; i++) {
            System.out.println(materias[i] + ": " + promediosMaterias[i]);
        }
        System.out.println("Promedio general: " + promedioGeneral);

        // Verificar aprobación
        if (promedioGeneral >= 70) {
            System.out.println("Aprobado");
        } else {
            System.out.println("Regularización");
        }
    }
}
