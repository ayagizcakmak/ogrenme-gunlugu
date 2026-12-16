# C++ Dinamik Bellek Yönetimi (new ve delete)

## Nerede karşılaştım?
Bilgisayar mühendisliği dersi kapsamında dinamik boyutlu diziler ve sınıf yapıları üzerinde çalışırken program çalışma zamanında bellek ayırma ihtiyacından dolayı bu konuyla karşılaştım.

## Ne öğrendim?
Program derlenirken boyutu bilinmeyen veriler için heap bölgesinden `new` operatörü ile dinamik olarak bellek ayrılabildiğini ve işimiz bittiğinde bellek sızıntısını (memory leak) önlemek için ayrılan alanın `delete` veya `delete[]` ile serbest bırakılması gerektiğini öğrendim.

## Örnek
    #include <iostream>
    using namespace std;

    int main() {
        int* dizi = new int[3]{10, 20, 30};
        cout << dizi[1] << endl; // Çıktı: 20
        delete[] dizi;
        dizi = nullptr;
        return 0;
    }

## Kaynak
[cppreference - Dynamic memory management](https://en.cppreference.com/w/cpp/memory)
