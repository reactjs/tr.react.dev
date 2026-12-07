---
title: renderToReadableStream
---

<Intro>

`renderToReadableStream`, bir React tree’yi bir [Readable Web Stream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) olarak render eder.

```js
const stream = await renderToReadableStream(reactNode, options?)
```

</Intro>

<InlineToc />

<Note>

Bu API, [Web Streams](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API) üzerine bağımlıdır. Node.js için bunun yerine [`renderToPipeableStream`](/reference/react-dom/server/renderToPipeableStream) kullanın.

</Note>

---

## Referans {/*reference*/}

### `renderToReadableStream(reactNode, options?)` {/*rendertoreadablestream*/}

`renderToReadableStream` fonksiyonunu çağırarak React tree’nizi HTML olarak bir [Readable Web Stream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) içine render edebilirsiniz.

```js
import { renderToReadableStream } from 'react-dom/server';

async function handler(request) {
  const stream = await renderToReadableStream(<App />, {
    bootstrapScripts: ['/main.js']
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

Client tarafında, server tarafından oluşturulan HTML’i interaktif hale getirmek için [`hydrateRoot`](/reference/react-dom/client/hydrateRoot) fonksiyonunu çağırın.

[Daha fazla örneği aşağıda inceleyin.](#usage)

#### Parametreler {/*parameters*/}

* `reactNode`: HTML’e render etmek istediğiniz bir React node. Örneğin `<App />` gibi bir JSX element’i. Bunun tüm dokümanı temsil etmesi beklenir, bu yüzden `App` component’i `<html>` etiketini render etmelidir.

<<<<<<< HEAD
* **optional** `options`: Streaming options içeren bir object.
  * **optional** `bootstrapScriptContent`: Belirtilirse, bu string inline bir `<script>` tag’i içine yerleştirilir.
  * **optional** `bootstrapScripts`: Sayfada emit edilecek `<script>` tag’leri için string URL’lerden oluşan bir array. [`hydrateRoot`](/reference/react-dom/client/hydrateRoot) çağıran `<script>`’i dahil etmek için bunu kullanın. Client tarafında React’i hiç çalıştırmak istemiyorsanız bunu atlayın.
  * **optional** `bootstrapModules`: `bootstrapScripts` ile benzerdir, ancak bunun yerine [`<script type="module">`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) emit eder.
  * **optional** `formState`: Bir [Server Function](/reference/rsc/server-functions) tarafından işlenen form submission’ından elde edilen form state. Sayfa, `permalink` ile [`useActionState`](/reference/react/useActionState) kullanan bir form’un submit edilmesine yanıt olarak render ediliyorsa, React’in hydration için HTML’e embed etmesi amacıyla elde edilen form state’i geçirin. Aynı value, client tarafında [`hydrateRoot`](/reference/react-dom/client/hydrateRoot#parameters)’a da geçirilmelidir. Bu işlem genellikle framework’ünüz tarafından gerçekleştirilir.
  * **optional** `identifierPrefix`: React’in [`useId`](/reference/react/useId) tarafından oluşturulan ID’ler için kullandığı string prefix. Aynı sayfada birden fazla root kullanırken conflict’leri önlemek için kullanışlıdır. [`hydrateRoot`](/reference/react-dom/client/hydrateRoot#parameters)’a geçirilen prefix ile aynı olmalıdır.
  * **optional** `importMap`: `imports` ve `scopes` property’lerini içeren bir [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) object’i. React, bunu herhangi bir module script’inden önce inline bir `<script type="importmap">` tag’i olarak emit eder. Böylece `<script type="module">` tag’leri (örneğin `bootstrapModules` üzerinden oluşturulanlar) bare module specifier’ları kullanabilir. <CanaryBadge /> `nonce` ayarlandığında, import map script’ine de uygulanır.
  * **optional** `maxHeadersLength`: `onHeaders`’a geçirilen header content’inin UTF-16 code unit cinsinden ölçülen maksimum toplam uzunluğu. Default değeri 2000’dir. Bu limite ulaşıldığında React, header’lara resource hint eklemeyi durdurur.
  * **optional** `namespaceURI`: Stream için root [namespace URI](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElementNS#important_namespace_uris)’sini içeren bir string. Default olarak normal HTML’dir. SVG için `'http://www.w3.org/2000/svg'`, MathML için `'http://www.w3.org/1998/Math/MathML'` geçirin.
  * **optional** `nonce`: [`script-src` Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src) kapsamında script’lere izin veren bir [`nonce`](http://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#nonce) string’i. Script ve style’lar için farklı nonce’lar kullanmak istiyorsanız, bunun yerine `script` ve `style` property’lerini içeren bir object geçirin.
  * <CanaryBadge /> **optional** `onBrowserBailout`: React’in [`browser()`](/reference/react-dom/browser) nedeniyle browser’ın replace etmesi için bir Suspense fallback bırakarak recover olduğunda çağırdığı bir callback. Browser-only render’ı açıklayan bir `Error` ve `componentStack` içeren bir `errorInfo` object’i alır. `browser`’a bir reason geçirildiyse, buna `error.cause` üzerinden erişilebilir. Default olarak React hiçbir şey yapmaz. [Browser-only rendering’in nasıl report edileceğine bakın.](/reference/react-dom/browser#reporting-browser-only-rendering-on-the-server)
  * **optional** `onError`: [Recoverable](#recovering-from-errors-outside-the-shell) olsun ya da [olmasın](#recovering-from-errors-inside-the-shell), server error oluştuğunda tetiklenen bir callback. Default olarak yalnızca `console.error` çağırır. [Crash report’ları loglamak](#logging-crashes-on-the-server) için override ederseniz, yine de `console.error` çağırdığınızdan emin olun. Shell emit edilmeden önce [status code’u ayarlamak](#setting-the-status-code) için de kullanabilirsiniz.
  * **optional** `onHeaders`: React, document için preconnect’ler ve stylesheet, font veya high-priority image preload’ları gibi resource hint’leri belirlediğinde tetiklenen bir callback. İlgili [`Link` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/link) value’sunu içeren bir [`Headers`](https://developer.mozilla.org/en-US/docs/Web/API/Headers) instance’ı alır. Böylece bu value’yu HTTP response header olarak veya [103 Early Hints](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) response olarak gönderebilirsiniz. Gönderilecek resource hint olmasa bile React bu callback’i çağırır. Header content’i `maxHeadersLength` ile sınırlandırılır.
  * **optional** `progressiveChunkSize`: Bir chunk içindeki byte sayısı. [Default heuristic hakkında daha fazla okuyun.](https://github.com/react/react/blob/14c2be8dac2d5482fda8a0906a31d239df8551fc/packages/react-server/src/ReactFizzServer.js#L210-L225)
  * **optional** `signal`: [Server rendering’i abort etmenizi](#aborting-server-rendering) ve geri kalanını client’ta render etmenizi sağlayan bir [abort signal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal).
=======
* **optional** `options`: An object with streaming options.
  * **optional** `bootstrapScriptContent`: If specified, this string will be placed in an inline `<script>` tag.
  * **optional** `bootstrapScripts`: An array of string URLs for the `<script>` tags to emit on the page. Use this to include the `<script>` that calls [`hydrateRoot`.](/reference/react-dom/client/hydrateRoot) Omit it if you don't want to run React on the client at all.
  * **optional** `bootstrapModules`: Like `bootstrapScripts`, but emits [`<script type="module">`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) instead.
  * **optional** `formState`: The form state from a form submission handled by a [Server Function](/reference/rsc/server-functions). If the page is rendered in response to a submission of a form that uses [`useActionState`](/reference/react/useActionState) with a `permalink`, pass the resulting form state so that React embeds it into the HTML for hydration. The same value must be passed to [`hydrateRoot`](/reference/react-dom/client/hydrateRoot#parameters) on the client. This is typically passed through by your framework.
  * **optional** `identifierPrefix`: A string prefix React uses for IDs generated by [`useId`.](/reference/react/useId) Useful to avoid conflicts when using multiple roots on the same page. Must be the same prefix as passed to [`hydrateRoot`.](/reference/react-dom/client/hydrateRoot#parameters)
  * **optional** `importMap`: An [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap) object with `imports` and `scopes` properties. React emits it as an inline `<script type="importmap">` tag before any module scripts, so that `<script type="module">` tags (for example, from `bootstrapModules`) can use bare module specifiers. <CanaryBadge /> When `nonce` is set, it is also applied to the import map script.
  * **optional** `maxHeadersLength`: The maximum total length of the header content passed to `onHeaders`, measured in UTF-16 code units. Defaults to 2000. Once the limit is reached, React stops adding resource hints to the headers.
  * **optional** `namespaceURI`: A string with the root [namespace URI](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElementNS#important_namespace_uris) for the stream. Defaults to regular HTML. Pass `'http://www.w3.org/2000/svg'` for SVG or `'http://www.w3.org/1998/Math/MathML'` for MathML.
  * **optional** `nonce`: A [`nonce`](http://developer.mozilla.org/en-US/docs/Web/HTML/Element/script#nonce) string to allow scripts for [`script-src` Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src). To use different nonces for scripts and styles, pass an object with `script` and `style` properties instead.
  * **optional** `onBrowserBailout`: A callback React calls when it recovers from [`browser()`](/reference/react-dom/browser) by leaving a Suspense fallback for the browser to replace. It receives an `Error` describing the browser-only render and an `errorInfo` object containing the `componentStack`. If a reason was passed to `browser`, it is available as `error.cause`. By default, React does nothing. [See how to report browser-only rendering.](/reference/react-dom/browser#reporting-browser-only-rendering-on-the-server)
  * **optional** `onError`: A callback that fires whenever there is a server error, whether [recoverable](#recovering-from-errors-outside-the-shell) or [not.](#recovering-from-errors-inside-the-shell) By default, this only calls `console.error`. If you override it to [log crash reports,](#logging-crashes-on-the-server) make sure that you still call `console.error`. You can also use it to [adjust the status code](#setting-the-status-code) before the shell is emitted.
  * **optional** `onHeaders`: A callback that fires when React has determined the resource hints for the document, such as preconnects and stylesheet, font, or high-priority image preloads. It receives a [`Headers`](https://developer.mozilla.org/en-US/docs/Web/API/Headers) instance containing the corresponding [`Link` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/link) value, so you can send it as an HTTP response header or as a [103 Early Hints](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) response. React calls it even when there are no resource hints to send. The header content is capped by `maxHeadersLength`.
  * **optional** `progressiveChunkSize`: The number of bytes in a chunk. [Read more about the default heuristic.](https://github.com/react/react/blob/14c2be8dac2d5482fda8a0906a31d239df8551fc/packages/react-server/src/ReactFizzServer.js#L210-L225)
  * **optional** `signal`: An [abort signal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) that lets you [abort server rendering](#aborting-server-rendering) and render the rest on the client.
>>>>>>> db4c455c987537e4f28a0ac10aa79f81e7756f05


#### Döndürür {/*returns*/}

`renderToReadableStream`, bir Promise döndürür:

- Eğer [shell](#specifying-what-goes-into-the-shell) render’ı başarılı olursa, bu Promise bir [Readable Web Stream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) ile çözülür.
- Eğer shell render’ı başarısız olursa, Promise reddedilir. [Bunu bir fallback shell göstermek için kullanabilirsiniz.](#recovering-from-errors-inside-the-shell)

Return stream’in ek bir özelliği vardır:

* `allReady`: Tüm render işlemi tamamlandığında çözülen bir Promise, bu hem [shell](#specifying-what-goes-into-the-shell) hem de tüm ek [içerik](#streaming-more-content-as-it-loads) için geçerlidir. Response döndürmeden önce `await stream.allReady` yapabilirsiniz [crawlers ve statik üretim için.](#waiting-for-all-content-to-load-for-crawlers-and-static-generation) Eğer bunu yaparsanız, progressive loading almazsınız. Stream, final HTML’i içerir.

---

## Kullanım {/*usage*/}

### React tree’ini HTML olarak bir Readable Web Stream içine render etmek {/*rendering-a-react-tree-as-html-to-a-readable-web-stream*/}

React tree’nizi HTML olarak bir [Readable Web Stream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) içine render etmek için `renderToReadableStream` fonksiyonunu çağırın.

```js [[1, 4, "<App />"], [2, 5, "['/main.js']"]]
import { renderToReadableStream } from 'react-dom/server';

async function handler(request) {
  const stream = await renderToReadableStream(<App />, {
    bootstrapScripts: ['/main.js']
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

<CodeStep step={1}>Root component</CodeStep> ile birlikte bir <CodeStep step={2}>bootstrap `<script>` yolları</CodeStep> listesi sağlamanız gerekir.. Root component’iniz **tüm dokümanı, root `<html>` etiketi dahil olmak üzere** döndürmelidir.

Örneğin, şöyle görünebilir:

```js [[1, 1, "App"]]
export default function App() {
  return (
    <html>
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <link rel="stylesheet" href="/styles.css"></link>
        <title>My app</title>
      </head>
      <body>
        <Router />
      </body>
    </html>
  );
}
```

React, [doctype](https://developer.mozilla.org/en-US/docs/Glossary/Doctype) ve <CodeStep step={2}>bootstrap `<script>` etiketlerini</CodeStep> oluşan HTML stream’ine enjekte edecektir:

```html [[2, 5, "/main.js"]]
<!DOCTYPE html>
<html>
  <!-- ... HTML from your components ... -->
</html>
<script src="/main.js" async=""></script>
```

Client tarafında, bootstrap script’iniz [tüm `document`’i `hydrateRoot` çağrısı ile hydrate etmelidir:](/reference/react-dom/client/hydrateRoot#hydrating-an-entire-document)

```js [[1, 4, "<App />"]]
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document, <App />);
```

Bu server tarafından oluşturulan HTML’e event listener’lar ekleyecek ve HTML’i interaktif hale getirecektir.

<DeepDive>

#### Build çıktısından CSS ve JS asset yollarını okumak {/*reading-css-and-js-asset-paths-from-the-build-output*/}

Final asset URL’leri (JavaScript ve CSS dosyaları gibi) genellikle build sonrası hash’lenir. Örneğin, `styles.css` yerine `styles.123456.css` gibi bir dosya ile karşılaşabilirsiniz. Statik asset dosya adlarını hash’lemek, aynı asset’in her farklı build’inin farklı bir dosya adına sahip olmasını garanti eder. Bu faydalıdır çünkü statik assetler için uzun süreli caching’i güvenle etkinleştirmenizi sağlar: belli bir isimdeki dosyanın içeriği hiçbir zaman değişmez.

Ancak, asset URL’lerini build sonrası öğreniyorsanız, bunları kaynak kodunuza koymanın bir yolu yoktur. Örneğin, daha önce JSX içine hardcode edilmiş `"/styles.css"` çalışmaz. Bunları kaynak kodunuzdan çıkarmak için, root component’iniz gerçek dosya adlarını bir prop olarak geçirilen bir map’ten okuyabilir:

```js {1,6}
export default function App({ assetMap }) {
  return (
    <html>
      <head>
        <title>My app</title>
        <link rel="stylesheet" href={assetMap['styles.css']}></link>
      </head>
      ...
    </html>
  );
}
```

Server tarafında, `<App assetMap={assetMap} />` render edin ve asset URL’lerini içeren `assetMap`’inizi geçin:

```js {1-5,8,9}
// Bu JSON’u build aracınızdan almanız gerekir, örneğin build çıktısından okuyabilirsiniz.
const assetMap = {
  'styles.css': '/styles.123456.css',
  'main.js': '/main.123456.js'
};

async function handler(request) {
  const stream = await renderToReadableStream(<App assetMap={assetMap} />, {
    bootstrapScripts: [assetMap['/main.js']]
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

Server artık `<App assetMap={assetMap} />` render ettiği için, client tarafında da `assetMap` ile render etmeniz gerekir; aksi takdirde hydration hataları oluşur. `assetMap`’i serialize edip client’a şöyle geçirebilirsiniz:

```js {9-10}
// Bu JSON’u build aracınızdan almanız gerekir.
const assetMap = {
  'styles.css': '/styles.123456.css',
  'main.js': '/main.123456.js'
};

async function handler(request) {
  const stream = await renderToReadableStream(<App assetMap={assetMap} />, {
    // Dikkat: Bunu stringify() ile güvenle dönüştürebilirsiniz çünkü bu veri kullanıcı tarafından üretilmiş değil.
    bootstrapScriptContent: `window.assetMap = ${JSON.stringify(assetMap)};`,
    bootstrapScripts: [assetMap['/main.js']],
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

Yukarıdaki örnekte, `bootstrapScriptContent` seçeneği client tarafında global `window.assetMap` değişkenini ayarlayan ekstra bir inline `<script>` etiketi ekler. Bu sayede client kodu aynı `assetMap`’i okuyabilir:

```js {4}
import { hydrateRoot } from 'react-dom/client';
import App from './App.js';

hydrateRoot(document, <App assetMap={window.assetMap} />);
```

Hem client hem de server, `App`’i aynı `assetMap` prop’u ile render eder; böylece herhangi bir hydration hatası oluşmaz.

</DeepDive>

---

### İçerik yüklendikçe stream etmek {/*streaming-more-content-as-it-loads*/}

Streaming, kullanıcının tüm veri server’da yüklenmeden önce içeriği görmeye başlamasını sağlar. Örneğin, bir profil sayfasını düşünün; burada bir kapak fotoğrafı, arkadaşlar ve fotoğraflar ile dolu bir yan panel ve bir gönderi listesi gösterilmektedir:

```js
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Sidebar>
        <Friends />
        <Photos />
      </Sidebar>
      <Posts />
    </ProfileLayout>
  );
}
```

Diyelim ki `<Posts />` için veri yüklemesi biraz zaman alıyor. İdeal olarak, gönderileri beklemeden kullanıcıya profil sayfasının geri kalanını göstermek istersiniz. Bunu yapmak için, [Posts’i bir `<Suspense>` sınırına sarın:](/reference/react/Suspense#displaying-a-fallback-while-content-is-loading)

```js {9,11}
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Sidebar>
        <Friends />
        <Photos />
      </Sidebar>
      <Suspense fallback={<PostsGlimmer />}>
        <Posts />
      </Suspense>
    </ProfileLayout>
  );
}
```

Bu, React’e `Posts` verilerini yüklemeden önce HTML’i stream etmeye başlamasını söyler. React önce loading fallback (`PostsGlimmer`) için HTML’i gönderir, ardından `Posts` verilerini yüklemeyi bitirdiğinde kalan HTML’i ve loading fallback’i bu HTML ile değiştiren inline bir `<script>` etiketi gönderir. Kullanıcı perspektifinden bakıldığında, sayfa önce `PostsGlimmer` ile görünür, sonra `Posts` ile değiştirilir.

Daha ayrıntılı bir yükleme sırası oluşturmak için [nested `<Suspense>` sınırları](/reference/react/Suspense#revealing-nested-content-as-it-loads) kullanabilirsiniz:

```js {5,13}
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Suspense fallback={<BigSpinner />}>
        <Sidebar>
          <Friends />
          <Photos />
        </Sidebar>
        <Suspense fallback={<PostsGlimmer />}>
          <Posts />
        </Suspense>
      </Suspense>
    </ProfileLayout>
  );
}
```


Bu örnekte, React sayfayı çok daha erken stream etmeye başlayabilir. Sadece `ProfileLayout` ve `ProfileCover` öncelikle render’ı tamamlamalıdır, çünkü bunlar herhangi bir `<Suspense>` sınırına sarılmamıştır. Ancak, `Sidebar`, `Friends` veya `Photos` veri yüklemesi gerektiriyorsa, React bunun yerine `BigSpinner` fallback HTML’ini gönderir. Daha fazla veri kullanılabilir hale geldikçe, içerik kademeli olarak gösterilmeye devam eder.

Streaming, React’in browser’da yüklenmesini veya uygulamanızın interaktif hale gelmesini beklemek zorunda değildir. Server’dan gelen HTML içeriği, herhangi bir `<script>` yüklenmeden önce kademeli olarak açığa çıkar.

[Streaming HTML’in nasıl çalıştığı hakkında daha fazla bilgi edinin.](https://github.com/reactwg/react-18/discussions/37)

<Note>

Yalnızca [`use`](/reference/react/use) ile okunan bir Promise gibi, [Suspense boundary’yi aktive eden](/reference/react/Suspense#what-activates-a-suspense-boundary) bir kaynaktan okunan data rendering sırasında suspend olur. Suspense, bir Effect veya event handler içinde fetch edilen data’yı detect etmez.

</Note>

---

### Shell’e nelerin dahil edileceğini belirtmek {/*specifying-what-goes-into-the-shell*/}

Herhangi bir `<Suspense>` sınırının dışında kalan uygulama kısmına *shell* denir:

```js {3-5,13,14}
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Suspense fallback={<BigSpinner />}>
        <Sidebar>
          <Friends />
          <Photos />
        </Sidebar>
        <Suspense fallback={<PostsGlimmer />}>
          <Posts />
        </Suspense>
      </Suspense>
    </ProfileLayout>
  );
}
```

Bu, kullanıcının görebileceği en erken yükleme durumunu belirler:

```js {3-5,13
<ProfileLayout>
  <ProfileCover />
  <BigSpinner />
</ProfileLayout>
```

Eğer tüm uygulamayı root’ta bir `<Suspense>` sınırına sararsanız, shell sadece o spinner’ı içerir. Ancak bu hoş bir kullanıcı deneyimi değildir çünkü ekranda büyük bir spinner görmek, biraz daha bekleyip gerçek layout’u görmekten daha yavaş ve can sıkıcı gelebilir. Bu yüzden genellikle `<Suspense>` sınırlarını, shell’in *minimal ama tamamlanmış* hissettirecek şekilde yerleştirirsiniz—tüm sayfa layout’unun bir iskeleti gibi.

`renderToReadableStream` asenkron çağrısı, tüm shell render edildikten hemen sonra bir `stream` ile çözülecektir. Genellikle, o zaman streaming’i başlatır ve o `stream` ile bir response oluşturup döndürürsünüz:

```js {5}
async function handler(request) {
  const stream = await renderToReadableStream(<App />, {
    bootstrapScripts: ['/main.js']
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

`stream` döndürüldüğü sırada, iç içe geçmiş `<Suspense>` sınırları içindeki component’ler hâlâ veri yüklüyor olabilir.

---

### Server’da crash’leri loglamak {/*logging-crashes-on-the-server*/}

Varsayılan olarak, server’daki tüm hatalar console’a loglanır. Bu davranışı override ederek crash raporlarını loglayabilirsiniz:

```js {4-7}
async function handler(request) {
  const stream = await renderToReadableStream(<App />, {
    bootstrapScripts: ['/main.js'],
    onError(error) {
      console.error(error);
      logServerCrashReport(error);
    }
  });
  return new Response(stream, {
    headers: { 'content-type': 'text/html' },
  });
}
```

Özel bir `onError` implementasyonu sağlarsanız, yukarıdaki gibi hataları console’a da loglamayı unutmayın.

---

### Shell içindeki hatalardan kurtulmak {/*recovering-from-errors-inside-the-shell*/}

Bu örnekte, shell `ProfileLayout`, `ProfileCover` ve `PostsGlimmer` içerir:

```js {3-5,7-8}
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Suspense fallback={<PostsGlimmer />}>
        <Posts />
      </Suspense>
    </ProfileLayout>
  );
}
```

Eğer bu component’ler render edilirken bir hata oluşursa, React’in client’a gönderebileceği anlamlı bir HTML olmayacaktır. Son çare olarak server render’a bağlı olmayan bir fallback HTML göndermek için `renderToReadableStream` çağrınızı bir `try...catch` bloğuna sarın:

```js {2,13-18}
async function handler(request) {
  try {
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        console.error(error);
        logServerCrashReport(error);
      }
    });
    return new Response(stream, {
      headers: { 'content-type': 'text/html' },
    });
  } catch (error) {
    return new Response('<h1>Something went wrong</h1>', {
      status: 500,
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

Eğer shell oluşturulurken bir hata oluşursa, hem `onError` hem de `catch` bloğunuz tetiklenir. Hata raporlaması için `onError`’u, fallback HTML göndermek için ise `catch` bloğunu kullanın. Fallback HTML’inizin bir hata sayfası olması gerekmez. Bunun yerine, uygulamanızı sadece client tarafında render eden alternatif bir shell içerebilirsiniz.

---

### ### Shell dışındaki hatalardan kurtulmak {/*recovering-from-errors-outside-the-shell*/}

Bu örnekte, `<Posts />` component’i `<Suspense>` ile sarılmıştır, bu yüzden shell’in bir parçası **değildir**:

```js {6}
function ProfilePage() {
  return (
    <ProfileLayout>
      <ProfileCover />
      <Suspense fallback={<PostsGlimmer />}>
        <Posts />
      </Suspense>
    </ProfileLayout>
  );
}
```

Eğer `Posts` component’inde veya içindeki bir yerde hata oluşursa, React [bundan kurtulmayı deneyecektir:](/reference/react/Suspense#providing-a-fallback-for-server-errors-and-client-only-content)

1. En yakın `<Suspense>` sınırı (`PostsGlimmer`) için loading fallback HTML’e emit edilir.
2. Server üzerinde `Posts` içeriğini render etmeye çalışmaktan vazgeçer.
3. JavaScript kodu client’ta yüklendiğinde, React `Posts`’i client üzerinde *yeniden deneyecektir*.

Eğer client üzerinde `Posts` render’ını yeniden denemek de başarısız olursa, React hatayı client’ta fırlatır. Render sırasında oluşan tüm hatalarda olduğu gibi, [en yakın parent error boundary](/reference/react/Component#static-getderivedstatefromerror) hatayı kullanıcıya nasıl göstereceğinizi belirler. Pratikte, kullanıcı, hatanın geri döndürülemez olduğundan emin olunana kadar bir loading göstergesi görür.

Eğer client üzerinde `Posts` render’ını yeniden denemek başarılı olursa, server’dan gelen loading fallback client render çıktısı ile değiştirilir. Kullanıcı server hatasının farkına varmaz. Ancak, server `onError` callback’i ve client [`onRecoverableError`](/reference/react-dom/client/hydrateRoot#hydrateroot) callback’leri tetiklenir, böylece hatadan haberdar olabilirsiniz.

---

### ### Status kodunu ayarlamak {/*setting-the-status-code*/}

Streaming bir takas getirir. Sayfanın içeriğini kullanıcıya daha erken gösterebilmek için mümkün olan en erken zamanda streaming başlatmak istersiniz. Ancak streaming başladıktan sonra response status kodunu artık ayarlayamazsınız.

Uygulamanızı [shell (tüm `<Suspense>` sınırlarının üstünde) ve kalan içerik](#specifying-what-goes-into-the-shell) olarak böldüğünüzde, bu sorunun bir kısmını çözmüş olursunuz. Eğer shell hata verirse, `catch` bloğunuz çalışır ve hata status kodunu ayarlamanıza imkan tanır. Aksi takdirde, uygulamanın client’ta kurtulabileceğini bildiğiniz için "OK" gönderebilirsiniz.

```js {11}
async function handler(request) {
  try {
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        console.error(error);
        logServerCrashReport(error);
      }
    });
    return new Response(stream, {
      status: 200,
      headers: { 'content-type': 'text/html' },
    });
  } catch (error) {
    return new Response('<h1>Something went wrong</h1>', {
      status: 500,
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

Eğer bir component shell’in *dışında* (yani bir `<Suspense>` sınırı içinde) hata fırlatırsa, React render’ı durdurmaz. Bu, `onError` callback’inin tetikleneceği anlamına gelir, ancak kodunuz `catch` bloğuna girmeden çalışmaya devam eder. Bunun nedeni, React’in bu hatadan client üzerinde kurtulmayı denemesi, [yukarıda açıklandığı gibi](#recovering-from-errors-outside-the-shell).

Ancak isterseniz, bir şeyin hata verdiğini kullanarak status kodunu ayarlayabilirsiniz:

```js {3,7,13}
async function handler(request) {
  try {
    let didError = false;
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        didError = true;
        console.error(error);
        logServerCrashReport(error);
      }
    });
    return new Response(stream, {
      status: didError ? 500 : 200,
      headers: { 'content-type': 'text/html' },
    });
  } catch (error) {
    return new Response('<h1>Something went wrong</h1>', {
      status: 500,
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

Bu, yalnızca başlangıç shell içeriği oluşturulurken meydana gelen shell dışındaki hataları yakalar; dolayısıyla kapsamlı değildir. Eğer bazı içerikler için bir hata oluşup oluşmadığını bilmek kritikse, o içeriği shell içine taşıyabilirsiniz.

---

### ### Farklı hataları farklı şekillerde işlemek {/*handling-different-errors-in-different-ways*/}

Kendi [`Error` alt sınıflarınızı](https://javascript.info/custom-errors) oluşturabilir ve hangi hatanın fırlatıldığını kontrol etmek için [`instanceof`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/instanceof) operatörünü kullanabilirsiniz. Örneğin, özel bir `NotFoundError` tanımlayıp component’inizden fırlatabilirsiniz. Ardından hatayı `onError` içinde kaydedebilir ve hata türüne bağlı olarak response döndürmeden önce farklı bir işlem yapabilirsiniz:

```js {2-3,5-15,22,28,33}
async function handler(request) {
  let didError = false;
  let caughtError = null;

  function getStatusCode() {
    if (didError) {
      if (caughtError instanceof NotFoundError) {
        return 404;
      } else {
        return 500;
      }
    } else {
      return 200;
    }
  }

  try {
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        didError = true;
        caughtError = error;
        console.error(error);
        logServerCrashReport(error);
      }
    });
    return new Response(stream, {
      status: getStatusCode(),
      headers: { 'content-type': 'text/html' },
    });
  } catch (error) {
    return new Response('<h1>Something went wrong</h1>', {
      status: getStatusCode(),
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

Unutmayın: Shell’i emit edip streaming’e başladıktan sonra status kodunu değiştiremezsiniz.

---

### ### Crawlers ve statik üretim için tüm içeriğin yüklenmesini beklemek {/*waiting-for-all-content-to-load-for-crawlers-and-static-generation*/}

Streaming, kullanıcı içeriği kullanılabilir hale geldikçe görebildiği için daha iyi bir kullanıcı deneyimi sunar.

Ancak, bir crawler sayfanızı ziyaret ettiğinde veya sayfaları build zamanında üretiyorsanız, tüm içeriğin önce yüklenmesini ve ardından final HTML çıktısının üretilmesini isteyebilirsiniz; kademeli olarak açığa çıkarmak yerine.

Tüm içeriğin yüklenmesini, `stream.allReady` Promise’ini await ederek bekleyebilirsiniz:

```js {12-15}
async function handler(request) {
  try {
    let didError = false;
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/main.js'],
      onError(error) {
        didError = true;
        console.error(error);
        logServerCrashReport(error);
      }
    });
    let isCrawler = // ... depends on your bot detection strategy ...
    if (isCrawler) {
      await stream.allReady;
    }
    return new Response(stream, {
      status: didError ? 500 : 200,
      headers: { 'content-type': 'text/html' },
    });
  } catch (error) {
    return new Response('<h1>Something went wrong</h1>', {
      status: 500,
      headers: { 'content-type': 'text/html' },
    });
  }
}
```

Normal bir ziyaretçi, kademeli olarak yüklenen içeriğin bir stream’ini alır. Bir crawler ise tüm veri yüklendikten sonra final HTML çıktısını alır. Ancak bu, crawler’ın *tüm* veriyi beklemesi gerektiği anlamına gelir; bazıları yavaş yüklenebilir veya hata verebilir. Uygulamanıza bağlı olarak, shell’i crawler’lara da göndermeyi tercih edebilirsiniz.

---

### Server render’ını iptal etmek {/*aborting-server-rendering*/}

Server render’ının belirli bir süre sonra "vazgeçmesini" sağlayabilirsiniz:

```js {3,4-6,9}
async function handler(request) {
  try {
    const controller = new AbortController();
    setTimeout(() => {
      controller.abort();
    }, 10000);

    const stream = await renderToReadableStream(<App />, {
      signal: controller.signal,
      bootstrapScripts: ['/main.js'],
      onError(error) {
        didError = true;
        console.error(error);
        logServerCrashReport(error);
      }
    });
    // ...
```

React, kalan loading fallback’ları HTML olarak flush eder ve geri kalan içeriği client üzerinde render etmeye çalışır.