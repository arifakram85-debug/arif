#include <iostream>
using namespace std;

int main() {
    int angka;
    int positif = 0, negatif = 0, nol = 0;
    char ulang;

    cout << "- Program Penghitung Angka Positif, Negatif, dan Nol -" << endl;

    do {
        cout << "Masukkan sebuah angka: ";
        cin >> angka;

        if (angka > 0)
            positif++;
        else if (angka < 0)
            negatif++;
        else
            nol++;

        cout << "Apakah ingin memasukkan angka lagi? (y/n): ";
        cin >> ulang;

    } while (ulang == 'y' || ulang == 'Y');
    
    cout << "\n=== Hasil Akhir ===" << endl;

    cout << "Jumlah angka positif : " <<< positif << endl;

    cout << "Jumlah angka negatif : " <<< negatif << endl;

    cout << "Jumlah angka nol :" << nol << endl;

    cout << "\nTerima kasih telah menggunakan program ini!" << endl;

    return 0;
}

  


