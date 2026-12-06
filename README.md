# proyecto-phaithon
Este ejercicio corresponde a la fase 5 problema 3 control de inventario y reabastecimiento 
// Fase 5 - Problema 3: Reabastecimiento de inventario
// Curso: Fundamentos de Programación (213022) - UNAD
Nombre: Duvan camilo de la hoz gonzalez 
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

const int FILAS = 6;     // número de artículos
const int COLUMNAS = 4;  // [Código, Nombre, Stock actual, Stock mínimo]

// Módulo: calcula la cantidad exacta a pedir de un artículo
int calcularCantidadAPedir(int stockActual, int stockMinimo) {
    if (stockActual < stockMinimo) {
        return stockMinimo - stockActual;   // faltante
    }
    return 0;                               // stock suficiente
}

int main() {
    // Matriz de inventario: [Código, Nombre, Stock actual, Stock mínimo]
    string inventario[FILAS][COLUMNAS] = {
        {"A001", "Teclado USB",       "15", "20"},
        {"A002", "Mouse inalambrico", "40", "25"},
        {"A003", "Monitor 24 pulg",   "5",  "10"},
        {"A004", "Cable HDMI",        "30", "30"},
        {"A005", "Disco SSD 500GB",   "2",  "8"},
        {"A006", "Memoria USB 64GB",  "50", "35"}
    };

    int totalArticulosAPedir = 0;
    int totalUnidades = 0;

    cout << "=== INFORME DE REABASTECIMIENTO ===" << endl;
    cout << left << setw(22) << "Articulo" << "Cantidad a pedir" << endl;
    cout << "-----------------------------------------" << endl;

    for (int i = 0; i < FILAS; i++) {
        string nombre = inventario[i][1];
        int stockActual = stoi(inventario[i][2]);
        int stockMinimo = stoi(inventario[i][3]);

        int cantidad = calcularCantidadAPedir(stockActual, stockMinimo);

        cout << left << setw(22) << nombre << cantidad << endl;

        if (cantidad > 0) {
            totalArticulosAPedir++;
            totalUnidades += cantidad;
        }
    }

    cout << "-----------------------------------------" << endl;
    cout << "Articulos a reabastecer: " << totalArticulosAPedir << endl;
    cout << "Total de unidades a pedir: " << totalUnidades << endl;
    return 0;
}
