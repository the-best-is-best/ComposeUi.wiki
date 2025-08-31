<!DOCTYPE html>
<html class="no-js">
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1" charset="UTF-8">
    <title>KAdaptiveUI</title>
    <link href="images/logo-icon.svg" rel="icon" type="image/svg">
    <script>var pathToRoot = "";</script>
    <script>document.documentElement.classList.replace("no-js","js");</script>
    <script>const storage = localStorage.getItem("dokka-dark-mode")
    if (storage == null) {
        const osDarkSchemePreferred = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches
        if (osDarkSchemePreferred === true) {
            document.getElementsByTagName["html"](0).classList.add("theme-dark")
        }
    } else {
        const savedDarkMode = JSON.parse(storage)
        if(savedDarkMode === true) {
            document.getElementsByTagName["html"](0).classList.add("theme-dark")
        }
    }
    </script>
<script type="text/javascript" src="https://unpkg.com/kotlin-playground@1/dist/playground.min.js" async="async"></script>
<script type="text/javascript" src="scripts/sourceset_dependencies.js" async="async"></script>
<link href="styles/style.css" rel="Stylesheet">
<link href="styles/main.css" rel="Stylesheet">
<link href="styles/prism.css" rel="Stylesheet">
<link href="styles/logo-styles.css" rel="Stylesheet">
<link href="styles/font-jb-sans-auto.css" rel="Stylesheet">
<link href="ui-kit/ui-kit.min.css" rel="Stylesheet">
<script type="text/javascript" src="scripts/clipboard.js" async="async"></script>
<script type="text/javascript" src="scripts/navigation-loader.js" async="async"></script>
<script type="text/javascript" src="scripts/platform-content-handler.js" async="async"></script>
<script type="text/javascript" src="scripts/main.js" defer="defer"></script>
<script type="text/javascript" src="scripts/prism.js" async="async"></script>
<script type="text/javascript" src="ui-kit/ui-kit.min.js" defer="defer"></script>
<script type="text/javascript" src="scripts/symbol-parameters-wrapper_deferred.js" defer="defer"></script>
</head>
<body>
    <div class="root">
    <nav class="navigation theme-dark" id="navigation-wrapper">
            <a class="library-name--link" href="index.html">
                    KAdaptiveUI
            </a>
        <button class="navigation-controls--btn navigation-controls--btn_toc ui-kit_mobile-only" id="toc-toggle"
                type="button">Toggle table of contents
        </button>
        <div class="navigation-controls--break ui-kit_mobile-only"></div>
        <div class="library-version" id="library-version">
        </div>
        <div class="navigation-controls">
        <div class="filter-section filter-section_loading" id="filter-section">
                <button class="platform-tag platform-selector common-like" data-active=""
                        data-filter=":KAdaptiveUI:dokkaHtml/appleMain">apple</button>
                <button class="platform-tag platform-selector common-like" data-active=""
                        data-filter=":KAdaptiveUI:dokkaHtml/commonMain">common</button>
                <button class="platform-tag platform-selector common-like" data-active=""
                        data-filter=":KAdaptiveUI:dokkaHtml/materialMain">material</button>
            <div class="dropdown filter-section--dropdown" data-role="dropdown" id="filter-section-dropdown">
                <button class="button button_dropdown filter-section--dropdown-toggle" role="combobox"
                        data-role="dropdown-toggle"
                        aria-controls="platform-tags-listbox"
                        aria-haspopup="listbox"
                        aria-expanded="false"
                        aria-label="Toggle source sets"
                ></button>
                <ul role="listbox" id="platform-tags-listbox" class="dropdown--list" data-role="dropdown-listbox">
                    <div class="dropdown--header"><span>Platform filter</span>
                        <button class="button" data-role="dropdown-toggle" aria-label="Close platform filter">
                            <i class="ui-kit-icon ui-kit-icon_cross"></i>
                        </button>
                    </div>
                        <li role="option" class="dropdown--option platform-selector-option common-like" tabindex="0">
                            <label class="checkbox">
                                <input type="checkbox" class="checkbox--input" id=":KAdaptiveUI:dokkaHtml/appleMain"
                                       data-filter=":KAdaptiveUI:dokkaHtml/appleMain"/>
                                <span class="checkbox--icon"></span>
                                apple
                            </label>
                        </li>
                        <li role="option" class="dropdown--option platform-selector-option common-like" tabindex="0">
                            <label class="checkbox">
                                <input type="checkbox" class="checkbox--input" id=":KAdaptiveUI:dokkaHtml/commonMain"
                                       data-filter=":KAdaptiveUI:dokkaHtml/commonMain"/>
                                <span class="checkbox--icon"></span>
                                common
                            </label>
                        </li>
                        <li role="option" class="dropdown--option platform-selector-option common-like" tabindex="0">
                            <label class="checkbox">
                                <input type="checkbox" class="checkbox--input" id=":KAdaptiveUI:dokkaHtml/materialMain"
                                       data-filter=":KAdaptiveUI:dokkaHtml/materialMain"/>
                                <span class="checkbox--icon"></span>
                                material
                            </label>
                        </li>
                </ul>
                <div class="dropdown--overlay"></div>
            </div>
        </div>
            <button class="navigation-controls--btn navigation-controls--btn_theme" id="theme-toggle-button"
                    type="button">Switch theme
            </button>
            <div class="navigation-controls--btn navigation-controls--btn_search" id="searchBar" role="button">Search in
                API
            </div>
        </div>
    </nav>
        <div id="container">
            <div class="sidebar" id="leftColumn">
                <div class="dropdown theme-dark_mobile" data-role="dropdown" id="toc-dropdown">
                    <ul role="listbox" id="toc-listbox" class="dropdown--list dropdown--list_toc-list"
                        data-role="dropdown-listbox">
                        <div class="dropdown--header">
                            <span>
                                    KAdaptiveUI
                            </span>
                            <button class="button" data-role="dropdown-toggle" aria-label="Close table of contents">
                                <i class="ui-kit-icon ui-kit-icon_cross"></i>
                            </button>
                        </div>
                        <div class="sidebar--inner" id="sideMenu"></div>
                    </ul>
                    <div class="dropdown--overlay"></div>
                </div>
            </div>
            <div id="main">
<div class="main-content" id="content" pageIds="KAdaptiveUI::////PointingToDeclaration//-1736706185">
  <div class="breadcrumbs"></div>
  <div class="cover ">
    <h1 class="cover"><span>KAdaptive</span><wbr></wbr><span><span>UI</span></span></h1>
  </div>
  <h2 class="">Packages</h2>
  <div class="table"><a data-name="-205186864%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.adaptive_circular_progressIndicator" id="-205186864%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.adaptive_circular_progressIndicator/index.html">io.github.tbib.kadaptiveui.adaptive_circular_progressIndicator</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-205186864%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="1925300412%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.adaptive_tile" id="1925300412%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.adaptive_tile/index.html">io.github.tbib.kadaptiveui.adaptive_tile</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="1925300412%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-2049612902%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.app_bar" id="-2049612902%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.app_bar/index.html">io.github.tbib.kadaptiveui.app_bar</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-2049612902%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-50752350%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.bottom_nav_bar" id="-50752350%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.bottom_nav_bar/index.html">io.github.tbib.kadaptiveui.bottom_nav_bar</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-50752350%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="1631224650%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.bottom_sheet" id="1631224650%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.bottom_sheet/index.html">io.github.tbib.kadaptiveui.bottom_sheet</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="1631224650%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-692073756%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.date_picker" id="-692073756%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.date_picker/index.html">io.github.tbib.kadaptiveui.date_picker</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-692073756%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="1737089255%2FPackages%2F-1236476393" anchor-label="io.github.tbib.kadaptiveui.date_picker.utils" id="1737089255%2FPackages%2F-1236476393" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.date_picker.utils/index.html">io.github.tbib.kadaptiveui.date_picker.utils</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="1737089255%2FPackages%2F-1236476393"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="738994631%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.dialog" id="738994631%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.dialog/index.html">io.github.tbib.kadaptiveui.dialog</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="738994631%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="96356746%2FPackages%2F-1919227883" anchor-label="io.github.tbib.kadaptiveui.dialog.utils" id="96356746%2FPackages%2F-1919227883" data-filterable-set=":KAdaptiveUI:dokkaHtml/commonMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/commonMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/commonMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.dialog.utils/index.html">io.github.tbib.kadaptiveui.dialog.utils</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="96356746%2FPackages%2F-1919227883"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">common</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-807805667%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.icon_button" id="-807805667%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.icon_button/index.html">io.github.tbib.kadaptiveui.icon_button</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-807805667%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="1584470591%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.icons" id="1584470591%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.icons/index.html">io.github.tbib.kadaptiveui.icons</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="1584470591%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="785508384%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.slider" id="785508384%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.slider/index.html">io.github.tbib.kadaptiveui.slider</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="785508384%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-1662272791%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.text_button" id="-1662272791%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.text_button/index.html">io.github.tbib.kadaptiveui.text_button</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-1662272791%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-481720411%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.time_picker" id="-481720411%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.time_picker/index.html">io.github.tbib.kadaptiveui.time_picker</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-481720411%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="485241043%2FPackages%2F-1736706185" anchor-label="io.github.tbib.kadaptiveui.toggle" id="485241043%2FPackages%2F-1736706185" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain,:KAdaptiveUI:dokkaHtml/commonMain,:KAdaptiveUI:dokkaHtml/materialMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.toggle/index.html">io.github.tbib.kadaptiveui.toggle</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="485241043%2FPackages%2F-1736706185"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
              <div class="platform-tag common-like">common</div>
              <div class="platform-tag common-like">material</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
<a data-name="-1957660394%2FPackages%2F-1236476393" anchor-label="io.github.tbib.kadaptiveui.utils" id="-1957660394%2FPackages%2F-1236476393" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain"></a>
    <div class="table-row" data-filterable-current=":KAdaptiveUI:dokkaHtml/appleMain" data-filterable-set=":KAdaptiveUI:dokkaHtml/appleMain">
      <div>
        <div class="main-subrow ">
          <div class=""><span class="inline-flex">
              <div><a href="-k-adaptive-u-i/io.github.tbib.kadaptiveui.utils/index.html">io.github.tbib.kadaptiveui.utils</a></div>
<span class="anchor-wrapper"><span class="anchor-icon" pointing-to="-1957660394%2FPackages%2F-1236476393"></span>
                <div class="copy-popup-wrapper "><span class="copy-popup-icon"></span><span>Link copied to clipboard</span></div>
              </span></span></div>
          <div class="pull-right">
            <div class="platform-tags no-gutters">
              <div class="platform-tag common-like">apple</div>
            </div>
          </div>
        </div>
        <div></div>
      </div>
    </div>
  </div>
</div>
    <div class="footer">
        <a href="#content" id="go-to-top-link" class="footer--button footer--button_go-to-top"></a>
        <span>© 2025 Copyright</span>
        <span class="pull-right">
            <span>Generated by </span>
            <a class="footer--link footer--link_external" href="https://github.com/Kotlin/dokka">
                <span>dokka</span>
            </a>
        </span>
    </div>
            </div>
        </div>
    </div>
</body>
</html>
