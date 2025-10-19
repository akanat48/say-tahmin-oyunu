#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int rastgeleSayi, tahmin, denemeSayisi;
    char tekrar;
    int secim, maxDeger;

    srand(time(NULL));

    do {

        printf("Zorluk seviyesi secin:\n");
        printf("1 - Kolay (1-50)\n");
        printf("2 - Orta (1-100)\n");
        printf("3 - Zor (1-500)\n");
        printf("Seciminiz: ");
        scanf("%d", &secim);

        if (secim == 1)
            maxDeger = 50;
        else if (secim == 2)
            maxDeger = 100;
        else if (secim == 3)
            maxDeger = 500;
        else {
            printf("Gecersiz secim! Varsayilan olarak Orta seviye secildi.\n");
            maxDeger = 100;
        }

        rastgeleSayi = rand() % maxDeger + 1;
        denemeSayisi = 0;

        printf("1 ile %d arasinda bir sayiyi tahmin edin!\n", maxDeger);

        do {
            printf("Tahmininiz: ");
            scanf("%d", &tahmin);

            if (tahmin <= 0 || tahmin > maxDeger) {
                printf("Girdiginiz sayi deger araliginda degil!!\n");
                continue;
            }

            denemeSayisi++;

            if (tahmin < rastgeleSayi) {
                printf("Daha buyuk bir sayi giriniz.\n");
            } else if (tahmin > rastgeleSayi) {
                printf("Daha kucuk bir sayi giriniz.\n");
            } else {
                printf("Tebrikler! %d denemede dogru bildiniz.\n", denemeSayisi);
            }

        } while (tahmin != rastgeleSayi && denemeSayisi < 8);

        if (tahmin != rastgeleSayi) {
            printf("Uzgunum, hakkiniz bitti. Dogru sayi: %d\n", rastgeleSayi);
        }

        printf("Tekrar oynamak ister misiniz? (E/e = Evet): ");
        scanf(" %c", &tekrar);

    } while (tekrar == 'E' || tekrar == 'e');

    printf("Gorusmek uzere!\n");
    return 0;
}
