---
title: preconnect
---

<Intro>

`preconnect`, kaynak yüklemeyi beklediğiniz bir sunucuya önceden bağlanmanızı sağlar.

```js
preconnect("https://example.com");
```

</Intro>

<InlineToc />

---

## Başvuru dokümanı {/*reference*/}

### `preconnect(href)` {/*preconnect*/}

Bir sunucuya önceden bağlanmak için `react-dom` içindeki `preconnect` fonksiyonunu çağırın.

```js
import { preconnect } from 'react-dom';

function AppRoot() {
  preconnect("https://example.com");
  // ...
}

```

[Daha fazla örnek için aşağıya bakınız.](#usage)

`preconnect` fonksiyonu, tarayıcıya verilen sunucuyla bir bağlantı açması gerektiğine dair bir ipucu verir. Tarayıcı bunu yapmayı seçerse, o sunucudan yüklenecek kaynaklar daha hızlı yüklenebilir.

#### Parametreler {/*parameters*/}

* `href`: bir string. Bağlanmak istediğiniz sunucunun URL'si.


#### Dönüş değeri {/*returns*/}

`preconnect` hiçbir şey döndürmez.

#### Uyarılar {/*caveats*/}

* Aynı sunucu için `preconnect`'i birden çok kez çağırmak, tek bir çağrıyla aynı etkiye sahiptir.
* Tarayıcıda `preconnect`'i her durumda çağırabilirsiniz: bir bileşeni render ederken, bir Effect içinde, bir olay yöneticisinde ve benzeri yerlerde.
* Sunucu taraflı render sırasında veya Sunucu Bileşenleri render edilirken `preconnect` yalnızca bir bileşeni render ederken ya da bir bileşenin render edilmesinden kaynaklanan asenkron bir bağlamda çağırırsanız etki eder. Diğer tüm çağrılar yok sayılır.
* İhtiyaç duyacağınız kaynakları tam olarak biliyorsanız, bunun yerine kaynakları hemen yüklemeye başlayan [diğer fonksiyonları](/reference/react-dom/#resource-preloading-apis) çağırabilirsiniz.
* Web sayfasının barındırıldığı sunucunun kendisine önceden bağlanmanın bir faydası yoktur, çünkü ipucu verildiği sırada bu sunucuyla zaten bağlantı kurulmuş olur.

---

## Kullanım {/*usage*/}

### Render sırasında önceden bağlanma {/*preconnecting-when-rendering*/}

Bir bileşenin alt elemanlarının belirli bir sunucudan harici kaynaklar yükleyeceğini biliyorsanız, o bileşeni render ederken `preconnect`'i çağırın.

```js
import { preconnect } from 'react-dom';

function AppRoot() {
  preconnect("https://example.com");
  return ...;
}
```

### Bir olay yöneticisinde önceden bağlanma {/*preconnecting-in-an-event-handler*/}

Harici kaynaklara ihtiyaç duyulacak bir sayfaya veya state'e geçmeden önce, bir olay yöneticisinde `preconnect`'i çağırın. Böylece işlem, yeni sayfa veya state render edilirken çağırmanıza kıyasla daha erken başlar.

```js
import { preconnect } from 'react-dom';

function CallToAction() {
  const onClick = () => {
    preconnect('http://example.com');
    startWizard();
  }
  return (
    <button onClick={onClick}>Start Wizard</button>
  );
}
```
