# C++ Set ve Get Fonksiyonları

## Kısa Özet

C++ dilinde nesne yönelimli programlamada kapsülleme (encapsulation) ilkesi gereği sınıfların `private` (özel) üyelerine dışarıdan doğrudan erişim kapatılır. Bu verilere güvenli bir şekilde değer atamak için `set` (setter), mevcut değerleri okumak için ise `get` (getter) fonksiyonları kullanılır.

## Küçük Örnek

```cpp
#include <iostream>
using namespace std;

class Ogrenci {
private:
    int yas;

public:
    void setYas(int y) {
        if (y > 0) yas = y;
    }
    int getYas() {
        return yas;
    }
};

int main() {
    Ogrenci ogr;
    ogr.setYas(20);
    cout << "Ogrenci Yasi: " << ogr.getYas() << endl;
    return 0;
}
```

## Karşılaştığım Zorluk ve Çözümü

`set` fonksiyonu içerisinde parametre adı ile sınıfın üye değişken adı aynı verildiğinde değer atamasının gerçekleşmediğini fark ettim. Bu sorunu `this->` işaretçisini kullanarak veya parametreye farklı bir isim vererek çözdüm.

## Sonraki Adım

Sınıflarda kurucu (constructor) fonksiyonlar ile `set` metotlarının birlikte nasıl kullanıldığını örnekler üzerinde inceleyeceğim.
