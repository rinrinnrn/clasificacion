#include <stdio.h>
#include <math.h>

int main() {
    double x1, x2, x3;

    // Solicitar x1 hasta que sea entero
    do {
        printf("Ingrese el primer numero (entero): ");
        scanf("%lf", &x1);
        if (x1 != (int)x1) {
            printf("El numero no es entero. Intente nuevamente.\n");
        }
    } while (x1 != (int)x1);

    // Solicitar x2 hasta que sea entero
    do {
        printf("Ingrese el segundo numero (entero): ");
        scanf("%lf", &x2);
        if (x2 != (int)x2) {
            printf("El numero no es entero. Intente nuevamente.\n");
        }
    } while (x2 != (int)x2);

    // Solicitar x3 hasta que sea entero
    do {
        printf("Ingrese el tercer numero (entero): ");
        scanf("%lf", &x3);
        if (x3 != (int)x3) {
            printf("El numero no es entero. Intente nuevamente.\n");
        }
    } while (x3 != (int)x3);

    // Convertimos a enteros
    int n1 = (int)x1;
    int n2 = (int)x2;
    int n3 = (int)x3;

    // Calcular módulo (valor absoluto)
    int mod1 = abs(n1);
    int mod2 = abs(n2);
    int mod3 = abs(n3);

    printf("\n--- Modulos ---\n");
    printf("Modulo de x1: %d\n", mod1);
    printf("Modulo de x2: %d\n", mod2);
    printf("Modulo de x3: %d\n", mod3);

    printf("\n--- Comparaciones ---\n");

    if (n1 == n2 && n2 == n3) {
        printf("Los tres numeros son iguales.\n");
    }

    if (n1 > n2) {
        printf("x1 es mayor que x2.\n");
    }

    if (n1 > n3) {
        printf("x1 es mayor que x3.\n");
    }

    if (n2 == n3) {
        printf("x2 es igual a x3.\n");
    }

    if (n2 > n1) {
        printf("x2 es mayor que x1.\n");
    }

    return 0;
}
