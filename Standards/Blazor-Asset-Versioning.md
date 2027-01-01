# Blazor Asset Versioning (Cache Busting)

Nach einem Deployment muss der nächste reguläre vollständige Seitenaufruf die
zur Anwendung passenden Stylesheets, Skripte und Bilder laden. Benutzer müssen
weder den Cache leeren noch Strg+F5 drücken. Zwischen Releases bleiben die URLs
stabil, sodass der Browser gespeicherte Dateien weiterverwenden kann.

[Geltungsbereich](#geltungsbereich) · [Entscheidungstabelle](#entscheidungstabelle) ·
[Umsetzung](#umsetzung) ·
[CSS-Isolation](#css-isolation) · [HTTP-Caching](#http-caching) ·
[Tests](#tests) · [Publish und Deployment](#publish-und-deployment) ·
[Referenzimplementierungen](#referenzimplementierungen)

## Geltungsbereich

- **Neue MyLibrary-Blazor-Anwendungen** mit serverseitig erzeugtem HTML und
  eigener Anwendungsversion müssen diesen Standard ab Projektanlage umsetzen.
- **Bestehende Anwendungen** im selben Geltungsbereich bei Analysen auf Lücken
  prüfen. Fehlende oder unvollständige Versionierung als Architekturabweichung
  mit betroffenen URLs, Risiko und Maßnahme dokumentieren. Eine Umstellung
  erfordert einen ausdrücklichen Änderungs- oder Modernisierungsauftrag.
- **Wiederverwendbare Webkomponenten** müssen mit und ohne Ressourcenversion
  funktionieren. Der Host aktiviert die Versionierung. Eine Aktualisierung
  der Bibliothek allein darf die URLs anderer Anwendungen nicht ändern.
- Für eigenständiges Blazor WebAssembly mit statischem Startdokument und für
  PWAs das Aktualisierungsverhalten gesondert beurteilen. Insbesondere bei
  Service Workern auch die Auslieferung von Startdokument und Offline-Inhalten
  prüfen. Das serverseitige Muster dafür nicht ungeprüft übernehmen.
- Reine Datenzugriffs-, Domain-, Konsolen- und Desktopprojekte ohne solche
  Webressourcen haben hieraus keine Pflichten.

## Entscheidungstabelle

Maßgeblich ist die tatsächlich angeforderte URL im veröffentlichten Host.
Ändert sich der Dateiname zuverlässig mit dem Inhalt, genügt dieser
Mechanismus. Die übrigen lokalen Ressourcen mit stabilen Namen müssen
gemäß der Tabelle versioniert oder revalidiert werden.

| Ressource | Strategie |
| --- | --- |
| Eigenes CSS mit festem Namen | Anwendungsversion |
| Generiertes `{AssemblyName}.styles.css` mit festem Namen | Anwendungsversion, einmal einbinden |
| Eigene Skripte und dynamische Module mit festem Namen | Anwendungsversion |
| Dynamische JavaScript-Module einer Razor Class Library (RCL) | Weitergereichte Anwendungsversion, ohne Angabe bisheriger Pfad |
| Favicon | Anwendungsversion |
| Anwendungssymbol in der Navigation | Anwendungsversion |
| Weitere lokale, releaseabhängige Bilder mit festem Namen | Anwendungsversion |
| Fingerprintetes CSS-Bundle | Vorhandenes Fingerprinting beibehalten |
| QuickGrid-CSS und -JavaScript mit festem Namen | Bei fehlender Versionierung gezielt revalidieren |
| Initiales HTML-Dokument | Aktualität prüfen, bei Bedarf Revalidierung sicherstellen |
| Automatisch versionierte Framework-Ressourcen | Framework-Mechanismus erhalten |
| Externe Ressourcen einschließlich CDN und externer Bilder | Vorhandene Strategie des Anbieters prüfen |
| Benutzerdateien und dynamische Dokumente | Fachlich geeignete eigene Strategie |

## Umsetzung

### Eine Versionsquelle

Die Ressourcenversion kommt ausschließlich aus `Application:Version`. Im
Abschnitt `Application` der vorhandenen `appsettings.json` stehen beispielsweise
die historischen Metadaten der Referenzanwendung.

```json
{
  "Application": {
    "Name": "iOrgaApp",
    "Version": "v0.8.1",
    "ReleaseDate": "2027-01-01"
  }
}
```

Die [Release-Checkliste](Release-Checklist.md) gilt weiterhin für Semantic
Versioning, Projektversion, Release Notes und Releasedatum. Das Datum und die
Bibliotheksversion sind keine Ersatzwerte. Keine eigene Asset-Version, parallele
Pflege in weiteren Konfigurationsdateien oder globale statische Variable einführen.

`MyLibrary.Blazor.Components` ab v0.8.1 in einer kompatiblen Version verwenden.
Die bestehende Registrierung in `Program.cs` vor `builder.Build()` bindet
`Application` an `IOptions<MyLibrary.Blazor.Components.ApplicationInfo>`.
Sie genügt auch für die Version im initialen HTML.

```csharp
using MyLibrary.Blazor.Components.DependencyInjection;

builder.Services.AddMyLibraryBlazorComponents(builder.Configuration);
```

### Öffentliche Schnittstelle

Die öffentliche statische Klasse `AssetVersioning` im Namespace
`MyLibrary.Blazor.Components` bietet die Methode
`public static string WithVersion(string url, string? version)`.
In Razor und C# diese Methode direkt oder über einen kurzen Aufruf mit der
Hostversion verwenden. Die URL-Verarbeitung bleibt in der Bibliothek.

- Der Helfer entfernt äußere Leerzeichen und ein führendes `v` oder `V`.
  `v0.8.1` und `0.8.1` liefern dieselbe Kennzeichnung. Fehlt danach ein Wert
  (auch bei `null`, Leerzeichen oder nur `v`), bleibt die gesamte URL unverändert.
- Bei lokalen Pfaden entfernt er alle vorhandenen Versionsparameter, auch
  `V` und das kodierte `%76`. Übrige nicht leere Query-Bestandteile behalten
  Reihenfolge, Wiederholungen und Kodierung. Ein einzelnes `v` mit URL-kodiertem
  Wert kommt ans Ende der Query, vor ein etwaiges Fragment.
- Der erneute Aufruf mit derselben Version liefert dieselbe URL. Leere URLs,
  reine Fragmente, absolute URLs (auch mit eigener Domain), `//`-Adressen,
  `data:` und `blob:` bleiben unverändert.

| Eingabe | Version | Ergebnis |
| --- | --- | --- |
| `css/forms.css` | `v0.8.1` | `css/forms.css?v=0.8.1` |
| `/favicon.ico` | `0.8.1` | `/favicon.ico?v=0.8.1` |
| `icons.svg?theme=light&v=alt#save` | `v0.8.1` | `icons.svg?theme=light&v=0.8.1#save` |
| `./js/editor.js?v=alt&V=2` | `v1.0.0-rc.1+test` | `./js/editor.js?v=1.0.0-rc.1%2Btest` |
| `app.css?v=alt` | `null` | `app.css?v=alt` |

### Dokument und Stylesheets

Die folgende `App.razor` zeigt die Reihenfolge der Stylesheets, die externe
Bootstrap-Einbindung und das unveränderte Blazor-Startskript der Referenz.
Die für den Render-Modus benötigten Importe sind hier explizit aufgeführt.
Andere Hosts verwenden ihren eigenen Assemblynamen, ihre Ressourcen und ihre
bestehende Basis-URL.

```razor
@using Microsoft.AspNetCore.Components.Web
@using static Microsoft.AspNetCore.Components.Web.RenderMode
@using MyLibrary.Blazor.Components
@inject Microsoft.Extensions.Options.IOptions<MyLibrary.Blazor.Components.ApplicationInfo> Application

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet"
        integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH"
        crossorigin="anonymous">

    <link rel="stylesheet" href="@AssetUrl("app.css")" />
    <link rel="stylesheet" href="@AssetUrl("iOrga.styles.css")" />
    <link href="@AssetUrl("css/forms.css")" rel="stylesheet" />
    <link href="@AssetUrl("css/tables.css")" rel="stylesheet" />
    <link href="@AssetUrl("css/layout.css")" rel="stylesheet" />
    <link href="@AssetUrl("css/components.css")" rel="stylesheet" />
    <link rel="icon" type="image/x-icon" href="@AssetUrl("/favicon.ico")" />
    <HeadOutlet />
</head>

<body>
    <Routes @rendermode="InteractiveServer" />
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz"
        crossorigin="anonymous">
    </script>
    <script src="_framework/blazor.web.js"></script>
</body>

</html>

@code {
    private string AssetUrl(string path) => AssetVersioning.WithVersion(path, Application.Value.Version);
}
```

Im Beispiel läuft die Anwendung unter `/`. Deshalb ergeben sich im Browser
folgende Pfade.

```text
/app.css?v=0.8.1
/iOrga.styles.css?v=0.8.1
/css/forms.css?v=0.8.1
/css/tables.css?v=0.8.1
/css/layout.css?v=0.8.1
/css/components.css?v=0.8.1
/favicon.ico?v=0.8.1
/iOrga.png?v=0.8.1
```

`iOrgaApp` ist der Anwendungsname, `iOrga` der Assemblyname. Für das stabile
Stylesheet der CSS-Isolation gilt `{AssemblyName}.styles.css?v={ApplicationVersion}`
mit dem normalisierten Versionswert.

### Symbole, Bilder und direkte Skripte

In `Layout/NavMenu.razor` verwendet der Host dieselbe Version für das
Anwendungssymbol. Größe und Position bleiben erhalten.

```razor
@using MyLibrary.Blazor.Components
@inject Microsoft.Extensions.Options.IOptions<MyLibrary.Blazor.Components.ApplicationInfo> Application

<img src="@AssetVersioning.WithVersion("/iOrga.png", Application.Value.Version)" width="30" height="30"/>
```

Relative Pfade beibehalten. Bei `<base href="/portal/" />` wird `css/forms.css`
unter `/portal/css/forms.css` aufgerufen. Ein führendes `/` verweist weiterhin
auf die Domainwurzel. Liegen die Symbole unterhalb der Anwendungsbasis,
`favicon.ico` und `iOrga.png` relativ einbinden. Der Helfer setzt keinen Basispfad.

Hat ein Host zusätzlich ein eigenes Skript oder ein releaseabhängiges Bild,
kann er im obigen `App.razor` dieselbe Methode verwenden. Diese beiden Pfade
sind Beispiele für eine Erweiterung.

```razor
<script src="@AssetUrl("js/app.js")"></script>
<img src="@AssetUrl("images/logo.svg")" alt="Logo" />
```

### Weitergabe an Komponenten

In der Referenz beginnt die interaktive Serverhierarchie bei `Routes` in
`App.razor`. Das folgende `Routes.razor` stellt die Version **innerhalb** dieser
Rendergrenze oberhalb von Authentifizierungszustand, Router, Layout und Seiten
bereit. Eine Kaskade außerhalb der interaktiven Grenze reicht dafür nicht aus.
Bei mehreren interaktiven Wurzeln die Versorgung jedes betroffenen Teilbaums prüfen.

```razor
@using Microsoft.AspNetCore.Components.Authorization
@using Microsoft.AspNetCore.Components.Routing
@inject Microsoft.Extensions.Options.IOptions<MyLibrary.Blazor.Components.ApplicationInfo> Application

<CascadingValue Name="MyLibrary.AssetVersion" Value="@Application.Value.Version" IsFixed="true">
    <CascadingAuthenticationState>
        <Router AppAssembly="typeof(Program).Assembly"
                AdditionalAssemblies="new[] {typeof(Client._Imports).Assembly }">
            <Found Context="routeData">
                <AuthorizeRouteView RouteData="@routeData"
                                    DefaultLayout="typeof(Layout.MainLayout)">
                    <NotAuthorized>
                        <h3>
                            Bitte melden Sie sich an, um auf diese Seite zuzugreifen.
                        </h3>
                    </NotAuthorized>
                    <Authorizing>
                        <h3>Authentifizierung...</h3>
                    </Authorizing>
                </AuthorizeRouteView>
                <FocusOnNavigate RouteData="routeData" Selector="h1" />
            </Found>
            <NotFound>
                <LayoutView Layout="@typeof(Layout.MainLayout)">
                    <p>Seite nicht gefunden.</p>
                </LayoutView>
            </NotFound>
        </Router>
    </CascadingAuthenticationState>
</CascadingValue>
```

Die zusätzliche Client-Assembly, das Layout und die Autorisierung gehören zum
gezeigten Host. Vorhandenes Routing und die Zugriffsregeln der Zielanwendung
beibehalten. `Application.Value.Version` ist ein `string`. `IsFixed="true"` passt
zur während der Sitzung unveränderten Release-Version. Die Komponenten empfangen
`string?` unter dem exakten Namen `MyLibrary.AssetVersion`. Die Referenz verwendet
diesen Namen direkt als Zeichenfolge.

### Dynamische JavaScript-Module

Das folgende Razor-Beispiel zeigt, wie eine interaktive Komponente die Version
empfängt und beim Import verwendet. Es nutzt den Modulpfad und den Export des
`MarkdownViewer`. Zur Vereinfachung steht der Diagramminhalt in diesem Beispiel
bereits beim ersten Rendern fest.

```razor
@using Microsoft.AspNetCore.Components
@using Microsoft.JSInterop
@using MyLibrary.Blazor.Components
@inject IJSRuntime JSRuntime
@implements IAsyncDisposable

<div @ref="content">@ChildContent</div>

@code {
    [Parameter] public RenderFragment? ChildContent { get; set; }

    [CascadingParameter(Name = "MyLibrary.AssetVersion")]
    private string? AssetVersion { get; set; }

    private ElementReference content;
    private IJSObjectReference? module;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (!firstRender) return;
        module = await JSRuntime.InvokeAsync<IJSObjectReference>("import",
            AssetVersioning.WithVersion("./_content/MyLibrary.Blazor.Components/markdownViewer.js", AssetVersion));
        await module.InvokeVoidAsync("renderMermaid", content);
    }

    public async ValueTask DisposeAsync()
    {
        if (module is null) return;
        try { await module.DisposeAsync(); }
        catch (JSDisconnectedException) { }
    }
}
```

Ohne Kaskade bleibt `AssetVersion` leer und das Modul wird unter dem bisherigen
Pfad geladen. Eine RCL benötigt dafür weder eine konkrete Hostkonfiguration
noch eine Abhängigkeit von iOrgaApp. Das Präfix `./` der Importpfade erhalten.

- `ConfirmDialog` importiert bei Bedarf
  `./_content/MyLibrary.Blazor.Components/Components/ConfirmDialog.razor.js`.
- `MultiSelectComboBox` verwendet
  `./_content/MyLibrary.Blazor.Components/Components/MultiSelectComboBox.razor.js`.
  Das gilt auch bei Verwendung durch `KostenstellenSelector`.
- `MarkdownViewer` importiert `markdownViewer.js` und ruft `renderMermaid` auf.
  Bei Diagrammen lädt das Modul bei Bedarf Mermaid. Folgeanfragen erben den
  Query-Parameter des Moduls nicht automatisch. Das Modul setzt ihn ausdrücklich
  auf der relativ zur Modul-URL aufgelösten Skriptadresse.

```javascript
const mermaid = new URL("./lib/mermaid/mermaid.min.js", import.meta.url);
const version = new URL(import.meta.url).searchParams.get("v");
if (version) mermaid.searchParams.set("v", version);
script.src = mermaid.href;
```

## CSS-Isolation

Das generierte Anwendungsstylesheet einmal in der vorgesehenen Reihenfolge
laden. Es enthält lokale isolierte Regeln und kann auf RCL-Bundles verweisen.
Eine veraltete Fassung kann deshalb sowohl falsche Layoutregeln als auch einen
Verweis auf eine beim Deployment entfernte Datei enthalten.

Im erzeugten `iOrga.styles.css` stehen beispielsweise diese beiden Importe.

```css
@import '_content/Microsoft.AspNetCore.Components.QuickGrid/Microsoft.AspNetCore.Components.QuickGrid.bundle.scp.css';
@import '_content/MyLibrary.Blazor.Components/MyLibrary.Blazor.Components.3hauu79jvf.bundle.scp.css';
```

`?v=…` am Anwendungsstylesheet wird weder an `@import` noch an `url(...)`
weitergereicht. Für jedes Ziel die tatsächlich veröffentlichte URL prüfen.
Das SDK erzeugt im zweiten Import einen Inhalts-Hash. Bei verändertem Bundle
verweist das neue Anwendungsstylesheet auf dessen neuen Namen. Ein gleicher
Hash bei unverändertem CSS ist korrekt. Der gezeigte Hash ist nur ein Beispiel.
Keine generierten Namen in Anwendungen oder Vorlagen festschreiben, Bundles
bearbeiten oder durch weitere Links doppelt laden.

## HTTP-Caching

### QuickGrid und andere Paketressourcen

Der Host stellt die Bibliotheksdateien über Static Web Assets unter `_content` bereit.
Im Referenzstand haben das oben gezeigte QuickGrid-Bundle und
`_content/Microsoft.AspNetCore.Components.QuickGrid/QuickGrid.razor.js` feste
Adressen. Die Anwendung ergänzt die bestehende Static-File-Middleware in
`Program.cs` nach der HTTPS-Weiterleitung und vor Authentifizierung und
Autorisierung. Der folgende Ausschnitt zeigt die Reihenfolge der Referenz.

```csharp
app.UseHttpsRedirection();

// Statische Dateien wie CSS, JS, Bilder
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = context =>
    {
        // QuickGrid verwendet feste Paketpfade für CSS und JS ohne Inhalts-Hash.
        if (context.Context.Request.Path.StartsWithSegments("/_content/Microsoft.AspNetCore.Components.QuickGrid"))
            context.Context.Response.Headers.CacheControl = "no-cache";
    }
});

// Authentication und Authorization aktivieren
app.UseAuthentication();
app.UseAuthorization();
```

`Cache-Control: no-cache` erlaubt das Speichern und verlangt vor der
Wiederverwendung eine Validierung. Bei passendem ETag kann der Server
`304 Not Modified` liefern. Die Regel erfasst nur den QuickGrid-Paketpfad.
Sie ist nur bei entsprechend stabilen und unzureichend versionierten URLs
erforderlich. Prüfen, welcher Handler im Zielhost die Dateien ausliefert.
Vorhandene Fingerprints, Boot-Manifeste und Blazor-Startlogik erhalten.
Keine pauschalen Regeln für `_framework` oder `_content` einführen.

### Initiales HTML und Versionswechsel

Die HTML-Antwort muss nach dem Deployment die aktuellen URLs enthalten.
Die tatsächlichen Header im Zielhost einschließlich vorgeschalteter Caches
prüfen. Im isolierten Referenzhost kam das HTML bereits mit
`Cache-Control: no-store, no-cache, max-age=0`. Falls der Host die Aktualität
bereits sicherstellt, entfällt zusätzliche Middleware. Andernfalls gezielt das
HTML revalidieren. Proxies müssen versionsabhängige URLs anhand der Query
unterscheiden.

Beispiel für zwei bereits versionierte Releases eines Hosts.

| Vorher | Nachher |
| --- | --- |
| `/app.css?v=0.8.0` | `/app.css?v=0.8.1` |
| `/iOrga.styles.css?v=0.8.0` | `/iOrga.styles.css?v=0.8.1` |

Die tatsächliche iOrgaApp v0.8.0 hatte noch keine Versionsparameter.
Bei einem Release mit geänderten Ressourcen die Anwendungsversion erhöhen.
Ein erneutes Deployment unter derselben Version kann alte Cache-Einträge
weiterverwenden. Der Wechsel greift beim nächsten vollständigen Seitenaufruf.
Ein automatisches Neuladen laufender Blazor-Sitzungen ist ein separates Thema.

### Zu vermeiden

- Keine Zeitstempel pro Aufruf, `DateTime.Now.Ticks` oder zufälligen GUIDs pro Rendern.
- Den Browser-Cache nicht generell deaktivieren und kein globales `no-store` für
  statische Dateien setzen. Keine pauschale Löschung von Browserdaten.
- Keine JavaScript-Reload-Schleifen. Beim Anwendungsstart kein Neuladen
  erzwingen. Benutzer nach Deployments nicht routinemäßig zu Strg+F5 auffordern.
- Keine hart codierten Ressourcenstände oder Versionsnummern in Razor,
  keine Kopie von `AssetVersioning` und keine manuellen Bundle-Änderungen.
- Keine IIS-Änderungen, wenn die Anwendung das Problem zuverlässig löst.

## Tests

### Bibliothek und Anwendung

Die Bibliothek prüft die URL-Regeln zentral in `AssetVersioningTests.cs`.
Dazu gehören einfache, relative und wurzelrelative URLs, Unterpfade, beide
Versionsformen, leere Werte, vorhandene und wiederholte Parameter, Fragmente,
Kodierung, wiederholte Aufrufe, Versionswechsel und externe URLs. Komponenten
mit und ohne Kaskade testen, einschließlich nachgeladener Skripte.

Konsumierende Anwendungen prüfen die Integration. Die Helfertests müssen sie
nicht duplizieren. Mit unterschiedlichen Konfigurationswerten das initiale HTML,
die Reihenfolge und Einmaligkeit der Stylesheets, Symbole, Modulimporte und
unveränderte externe URLs prüfen. Bei erneutem Rendern müssen die URLs stabil
bleiben. Basisadresse, Unterpfade, Rendergrenzen und die bisherige Darstellung
in die Prüfung einbeziehen.

### Browserregressionstest

Ein Versionswechsel mit gefülltem Browser-Cache gehört zur Abnahme.
Für automatisierte Tests einen isolierten Host mit Testdaten gemäß den
[Testing Standards](Testing-Standards.md) verwenden. Bewährt sind Microsoft
Edge und Google Chrome. Ein Erstaufruf mit leerem Cache belegt den Wechsel
nicht. Bei einer neuen Anwendung ohne Vorgänger kann ein zweiter Teststand
mit anderer Anwendungsversion den Wechsel abbilden.

1. Vorherigen Stand starten und in einem Browserprofil mit aktivem HTTP-Cache öffnen.
2. Relevante Seiten aufrufen und auch Komponenten mit verzögerten Importen bedienen.
3. Vollständig erneut aufrufen. Anhand der Browserdaten und Serveranfragen
   belegen, dass zuvor geladene Ressourcen aus dem Cache genutzt werden können.
4. Den Stand unter derselben Origin ersetzen. Protokoll, Host, Port, Basispfad,
   Browserprofil und Cache unverändert lassen.
5. Die Anwendung regulär vollständig aufrufen. Keine Cache-Löschung, kein
   Strg+F5 und keine Entwickleroption „Disable cache“. Das Testwerkzeug darf
   den Cache auch durch Netzwerküberwachung oder Request-Interception nicht abschalten.
6. HTML, neue URLs, HTTP-Antworten, CSS-Importe und dynamische Module prüfen.
   Fehlende Ressourcen, JavaScript-Fehler, doppelte Styles und Reload-Schleifen ausschließen.
7. Darstellung und Bedienung prüfen. Berechnete Styles oder Layoutmaße mit dem
   erwarteten Stand vergleichen, möglichst zusätzlich Screenshots festhalten.
8. Denselben Stand wieder aufrufen. Stabile URLs, Cache-Treffer und bei
   revalidierten Ressourcen die Serverantwort kontrollieren.

Ein zweiter simulierter Wechsel mit geändertem CSS und neuem Bundle-Namen
ist besonders sinnvoll, wenn sich das CSS der beiden Releases nicht unterscheidet.

## Publish und Deployment

Ein erfolgreicher Build belegt die Auslieferung nicht. Bei der Release-Vorbereitung
die [Release-Checkliste](Release-Checklist.md) mit dem endgültigen Versionsstand
anwenden. Im Publish-Verzeichnis Anwendungsversion und Bibliotheksstand prüfen.
Alle benötigten Stylesheets, Symbole, Bilder, Module und importierten Bundles
müssen vorhanden sein. Die Importpfade relativ zur jeweiligen CSS-Datei auflösen.

Bei einem beauftragten Deployment installierte Dateien und Versionen mit dem
Publish vergleichen. Anschließend die tatsächlich ausgelieferten URLs, Inhalte
und HTTP-Header kontrollieren und den regulären Browseraufruf mit vorhandenem
Cache prüfen. Testhost und installierten Stand im Prüfbericht unterscheiden.

## Referenzimplementierungen

Die folgenden historischen Stände illustrieren den Standard. Neuere kompatible
Bibliotheksversionen können verwendet werden.

- [MyLibrary.Blazor.Components v0.8.1](https://github.com/JEMPP/MyLibrary.Blazor.Components/releases/tag/v0.8.1)
  (Commit `9d9c53c`) enthält `MyLibrary.Blazor.Components/AssetVersioning.cs`,
  die abwärtskompatiblen Modulimporte und
  `MyLibrary.Blazor.Components.Tests/AssetVersioningTests.cs`. Unter
  `MyLibrary.Blazor.Components.Tests/Browser/` prüfen `confirmDialog.test.mjs`,
  `filters.test.mjs` und `markdownViewer.test.mjs` Unterpfade und Modulverhalten.
- [iOrgaApp v0.8.1](https://github.com/JEMPP/iOrgaApp/releases/tag/v0.8.1)
  (Commit `8cc72d0`) ist die erste produktive Referenz. Unter `iOrga/iOrga/`
  zeigen `Components/App.razor`, `Components/Routes.razor`,
  `Components/Layout/NavMenu.razor` und `Program.cs` die Integration.
  `iOrga.Tests/Components/AppAssetsTests.cs` prüft das Startdokument.
  [BrowserTests/cache.mjs](https://github.com/JEMPP/iOrgaApp/blob/8cc72d0d1c82ed009d41841d3a1250bf11f34a73/BrowserTests/cache.mjs)
  vergleicht zwei lokale Publishes und einen simulierten Folgestand über
  `BrowserTests/Program.cs`. Nur der Testhost verwendet für eigene Dateien
  gezielt `public, max-age=3600`, damit sie beim Wechsel noch im Cache liegen.
  Der Test vergleicht passive Browserereignisse mit den beim Server
  eingegangenen Anfragen. Nach dem IIS-Deployment am
  01.01.2027 wurde der erste normale Aufruf mit vorhandenem Cache auch in
  Edge und Chrome erfolgreich geprüft.
