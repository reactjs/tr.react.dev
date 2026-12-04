---
title: prefetchDNS
---

<Intro>

`prefetchDNS`, kaynak yüklemeyi beklediğiniz bir sunucunun IP adresini önceden sorgulamanızı sağlar.

```js
prefetchDNS("https://example.com");
```

</Intro>

<InlineToc />

---

## Başvuru dokümanı {/*reference*/}

### `prefetchDNS(href)` {/*prefetchdns*/}

Bir sunucunun adresini sorgulamak için `react-dom` içindeki `prefetchDNS` fonksiyonunu çağırın.

```js
import { prefetchDNS } from 'react-dom';

function AppRoot() {
  prefetchDNS("https://example.com");
  // ...
}

```

[Daha fazla örnek için aşağıya bakınız.](#usage)

`prefetchDNS` fonksiyonu, tarayıcıya verilen sunucunun IP adresini sorgulaması gerektiğine dair bir ipucu verir. Tarayıcı bunu yapmayı seçerse, o sunucudan yüklenecek kaynaklar daha hızlı yüklenebilir.

#### Parametreler {/*parameters*/}

* `href`: bir string. Bağlanmak istediğiniz sunucunun URL'si.

#### Dönüş değeri {/*returns*/}

`prefetchDNS` hiçbir şey döndürmez.

#### Uyarılar {/*caveats*/}

* Aynı sunucu için `prefetchDNS`'i birden çok kez çağırmak, tek bir çağrıyla aynı etkiye sahiptir.
* Tarayıcıda `prefetchDNS`'i her durumda çağırabilirsiniz: bir bileşeni render ederken, bir Effect içinde, bir olay yöneticisinde ve benzeri yerlerde.
* Sunucu taraflı render sırasında veya Sunucu Bileşenleri render edilirken `prefetchDNS` yalnızca bir bileşeni render ederken ya da bir bileşenin render edilmesinden kaynaklanan asenkron bir bağlamda çağırırsanız etki eder. Diğer tüm çağrılar yok sayılır.
* İhtiyaç duyacağınız kaynakları tam olarak biliyorsanız, bunun yerine kaynakları hemen yüklemeye başlayan [diğer fonksiyonları](/reference/react-dom/#resource-preloading-apis) çağırabilirsiniz.
* Web sayfasının barındırıldığı sunucunun kendisi için önceden DNS sorgusu yapmanın bir faydası yoktur, çünkü ipucu verildiği sırada bu sunucunun adresi zaten sorgulanmış olur.
* [`preconnect`](/reference/react-dom/preconnect) ile karşılaştırıldığında, çok sayıda alan adına tahmine dayalı olarak bağlanıyorsanız `prefetchDNS` daha iyi bir seçenek olabilir. Bu durumda önceden bağlantı kurmanın getirdiği ek yük, sağladığı faydadan daha ağır basabilir.

---

## Kullanım {/*usage*/}

### Render sırasında DNS'i önceden sorgulama {/*prefetching-dns-when-rendering*/}

Bir bileşenin alt elemanlarının belirli bir sunucudan harici kaynaklar yükleyeceğini biliyorsanız, o bileşeni render ederken `prefetchDNS`'i çağırın.

```js
import { prefetchDNS } from 'react-dom';

function AppRoot() {
  prefetchDNS("https://example.com");
  return ...;
}
```

### Bir olay yöneticisinde DNS'i önceden sorgulama {/*prefetching-dns-in-an-event-handler*/}

Harici kaynaklara ihtiyaç duyulacak bir sayfaya veya state'e geçmeden önce, bir olay yöneticisinde `prefetchDNS`'i çağırın. Böylece işlem, yeni sayfa veya state render edilirken çağırmanıza kıyasla daha erken başlar.

```js
import { prefetchDNS } from 'react-dom';

function CallToAction() {
  const onClick = () => {
    prefetchDNS('http://example.com');
    startWizard();
  }
  return (
    <button onClick={onClick}>Start Wizard</button>
  );
}
```
