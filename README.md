# Matematik_Odev
#include <stdio.h>
#include <math.h>
#include <stdlib.h>


void soru1();
void soru2();
void soru3();
void soru4();
void soru5();
void soru6();
void soru7();
void soru8();
void soru9();
void soru10();

int main() {
    int secim;
    do {
        printf("\n--- MATEMATIK-1 ODEV COZUMLERI ---\n");
        printf("Lutfen cozumunu gormek istediginiz soruyu secin (1-10):\n");
        printf("Cikis icin 0'a basin.\n");
        printf("Seciminiz: ");
        scanf("%d", &secim);

        switch(secim) {
            case 1: soru1(); break;
            case 2: soru2(); break;
            case 3: soru3(); break;
            case 4: soru4(); break;
            case 5: soru5(); break;
            case 6: soru6(); break;
            case 7: soru7(); break;
            case 8: soru8(); break;
            case 9: soru9(); break;
            case 10: soru10(); break;
            case 0: printf("Cikis yapiliyor...\n"); break;
            default: printf("Gecersiz secim!\n");
        }
    } while(secim != 0);

    return 0;
}

void soru1() {
    printf("\n--- SORU 1 ---\n");
    printf("Fonksiyon: f(x) = x^(2/3) - x^(-1/2)\n");
    printf("Turev sonucu: f'(x) = (2/3)x^(-1/3) + (1/2)x^(-3/2)\n");
}

void soru2() {
    printf("\n--- SORU 2 ---\n");
   
    double t = 2.0; 
    printf("t = %.0f noktasi icin hesaplaniyor...\n", t);
    
    double dxdt = 2 * t;        // x'(t) = 2t
    double dydt = 3 * t * t - 1; // y'(t) = 3t^2 - 1
    
    double sonuc = dydt / dxdt;
    
    printf("dy/dx = (3t^2 - 1) / (2t)\n");
    printf("Sonuc: %.2f (veya kesirli olarak 11/4)\n", sonuc);
}

void soru3() {
    printf("\n--- SORU 3 ---\n");
    printf("Fonksiyon: f(x) = x^cos(x)\n");
    printf("Logaritmik turev yontemi ile:\n");
    printf("Sonuc: f'(x) = x^cos(x) * (cos(x)/x - sin(x)*ln(x))\n");
}

void soru4() {
    printf("\n--- SORU 4 ---\n");
    printf("f(x) = x^3 - 2x^2 + x - 5, Egim m=5\n");
    printf("Turev: 3x^2 - 4x + 1 = 5 => 3x^2 - 4x - 4 = 0\n");
    
    
    double a = 3, c = -4;
    printf("Apsisler carpimi (c/a) = %.2f / %.2f = %.2f\n", c, a, c/a);
}

void soru5() {
    printf("\n--- SORU 5 ---\n");
    printf("f(x) = 2x^3 - 3x^2 - 12x + 5, Aralik [-2, 3]\n");
    
    
    double x_vals[] = {-2, -1, 2, 3};
    double max_val = -9999; // Baslangic icin kucuk bir deger
    
    for(int i=0; i<4; i++) {
        double x = x_vals[i];
        double y = 2*pow(x,3) - 3*pow(x,2) - 12*x + 5;
        printf("x = %2.0f icin f(x) = %3.0f\n", x, y);
        if(y > max_val) max_val = y;
    }
    printf("---------------------------\n");
    printf("Mutlak Maksimum Deger: %.0f\n", max_val);
}

void soru6() {
    printf("\n--- SORU 6 ---\n");
    printf("f(x) = (x^2 + 1) / (x - 2)\n");
    printf("Bolum kurali uygulanir:\n");
    printf("Sonuc: f'(x) = (x^2 - 4x - 1) / (x - 2)^2\n");
}

void soru7() {
    printf("\n--- SORU 7 ---\n");
    
    double t = 2.0;
    printf("t = %.0f noktasi icin egim hesaplaniyor...\n", t);
    
    
    double egim = (3*t*t - 3) / (2*t);
    printf("Egim (m) = %.2f (veya kesirli olarak 9/4)\n", egim);
}

void soru8() {
    printf("\n--- SORU 8 ---\n");
    printf("f(x) = x^sin(x)\n");
    printf("Sonuc: f'(x) = x^sin(x) * (cos(x)*ln(x) + sin(x)/x)\n");
}

void soru9() {
    printf("\n--- SORU 9 ---\n");
    printf("y = 6x^5 - 8x^4 + 2x^3 - 3x + 5\n");
    printf("4. Turev: 720x - 192\n");
}

void soru10() {
    printf("\n--- SORU 10 ---\n");
    
    double x = 0.0;
    printf("f(x) = e^x / (x+1), x=%.0f noktasinda turev\n", x);
    
   
    double sonuc = (x * exp(x)) / pow((x+1), 2);
    printf("f'(0) = %.2f\n", sonuc);
}
