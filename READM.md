# [Emir Satı]
# [210408012]

## React Native Lab 2: Building an Interactive Todo List App

Bu proje, "Mobile Programming - Lab 7" dersi kapsamında geliştirilen interaktif bir "Todo List" (Yapılacaklar Listesi) uygulamasıdır.

### Proje Yapısı

Proje, standart bir Expo (React Native) yapısı kullanır:

* **`App.js`**: Ana uygulama bileşenidir. Tüm state (durum) yönetimi, input (giriş) işlemleri ve liste mantığı bu dosyada yer alır.
* **`components/TodoItem.js`**: Listedeki her bir "yapılacak" öğesini gösteren yeniden kullanılabilir bileşendir. `Pressable` özelliği sayesinde silme işlemini de yönetir.
* **`assets/`**: Resim, font gibi statik dosyalar içindir (Bu projede kullanılmadı).
* **`app.json`**: Expo proje yapılandırma dosyası.
* **`package.json`**: Proje bağımlılıklarını ve script'lerini yönetir.

### Uygulamayı Çalıştırma Talimatları

1.  Projeyi klonladıktan veya indirdikten sonra, terminalde proje kök dizinine gidin.
2.  Gerekli paketleri kurun:
    ```bash
    npm install
    ```
3.  Uygulamayı başlatın:
    ```bash
    npx expo start
    ```
4.  Telefonunuzdaki **Expo Go** uygulaması ile terminalde çıkan QR kodu taratın.