
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Marcondes MMO" />
  <link id="manifestPwa" rel="manifest" href="" />
  <title>marcondes mão na obra — suporte de pagamentos</title>

  <!-- Aplica o tema salvo em cache imediatamente para evitar piscar a cor antiga -->
  <script>
    (function () {
      try {
        var raw = localStorage.getItem("mmo_tema_cache_v1");
        if (!raw) return;
        var t = JSON.parse(raw);
        if (!t || !t.corFundo) return;
        var r = document.documentElement;
        var hexToRgb = function (h) {
          var m = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(h || "");
          return m ? [parseInt(m[1], 16), parseInt(m[2], 16), parseInt(m[3], 16)] : null;
        };
        var lum = function (rgb) {
          return rgb ? (0.299 * rgb[0] + 0.587 * rgb[1] + 0.114 * rgb[2]) : 0;
        };
        var ajustarBrilho = function (hex, fator) {
          var rgb = hexToRgb(hex);
          if (!rgb) return hex;
          return "#" + rgb.map(function (c) {
            return Math.max(0, Math.min(255, Math.round(c * fator))).toString(16).padStart(2, "0");
          }).join("");
        };
        var rgbFundo = hexToRgb(t.corFundo);
        var rgbCab = hexToRgb(t.corCabecalho || t.corFundo);
        var rgbPrim = hexToRgb(t.corPrimaria || "#059669");
        var rgbDest = hexToRgb(t.corDestaque || "#0284c7");
        var ehClaro = Boolean(t.claro) || lum(rgbFundo) > 165;

        r.style.setProperty("--cor-fundo", t.corFundo);
        r.style.setProperty("--cor-cabecalho", t.corCabecalho || t.corFundo);
        if (rgbCab) {
          r.style.setProperty("--cor-cabecalho-alpha", "rgba(" + rgbCab[0] + "," + rgbCab[1] + "," + rgbCab[2] + ",0.95)");
        }
        r.style.setProperty("--cor-primaria", t.corPrimaria || "#059669");
        r.style.setProperty("--cor-primaria-hover", ajustarBrilho(t.corPrimaria || "#059669", ehClaro ? 0.9 : 1.12));
        r.style.setProperty("--cor-primaria-texto", lum(rgbPrim) > 165 ? "#0f172a" : "#ffffff");
        r.style.setProperty("--cor-destaque", t.corDestaque || "#0284c7");
        r.style.setProperty("--cor-destaque-hover", ajustarBrilho(t.corDestaque || "#0284c7", ehClaro ? 0.9 : 1.12));
        r.style.setProperty("--cor-destaque-texto", lum(rgbDest) > 165 ? "#0f172a" : "#ffffff");
        r.style.setProperty("--cor-borda-foto", t.corBordaFoto || "#facc15");
        r.setAttribute("data-tema-claro", ehClaro ? "true" : "false");
        r.style.setProperty("--esquema-cor", ehClaro ? "light" : "dark");
        var metaTheme = document.querySelector('meta[name="theme-color"]');
        if (metaTheme) metaTheme.setAttribute("content", t.corCabecalho || t.corFundo);
      } catch (e) {}
    })();
  </script>

  <!-- Fonte Inter para leitura clara em celular e computador -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Biblioteca QRCodeJS para gerar QR Code Pix real (BR Code) no navegador -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <!-- Biblioteca jsPDF para gerar contratos em PDF e converter fotos de comprovante -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

  <style>
    :root {
      --cor-fundo: #020617;
      --cor-cabecalho: #0f172a;
      --cor-cabecalho-alpha: rgba(15, 23, 42, 0.95);
      --cor-superficie: rgba(15, 23, 42, 0.55);
      --cor-input: #020617;
      --cor-texto: #e2e8f0;
      --cor-texto-titulo: #f8fafc;
      --cor-texto-sec: #94a3b8;
      --cor-borda: #1e293b;
      --cor-borda-forte: #334155;
      --cor-primaria: #059669;
      --cor-primaria-hover: #10b981;
      --cor-primaria-texto: #ffffff;
      --cor-destaque: #0284c7;
      --cor-destaque-hover: #0ea5e9;
      --cor-destaque-texto: #ffffff;
      --cor-borda-foto: #facc15;
      --esquema-cor: dark;
    }

    * {
      box-sizing: border-box;
      font-family: "Inter", system-ui, -apple-system, Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--cor-fundo);
      color: var(--cor-texto);
      color-scheme: var(--esquema-cor);
      overflow-x: hidden;
      min-height: 100vh;
    }

    /* Aplicação dinâmica das cores do painel em todo o aplicativo */
    body,
    main.bg-slate-950 {
      background-color: var(--cor-fundo) !important;
      color: var(--cor-texto) !important;
    }

    header.tema-header {
      background-color: var(--cor-cabecalho-alpha) !important;
      border-color: var(--cor-borda) !important;
    }

    .tema-foto-borda {
      border-color: var(--cor-borda-foto) !important;
    }

    nav.tema-nav-inferior {
      background-color: var(--cor-cabecalho-alpha) !important;
      border-color: var(--cor-borda) !important;
    }

    .tema-barra-primaria,
    #btnBarraVoltar,
    #btnBarraPix,
    .bg-emerald-600 {
      background-color: var(--cor-primaria) !important;
      color: var(--cor-primaria-texto) !important;
    }

    .tema-barra-primaria #btnBarraVoltar:hover,
    .tema-barra-primaria #btnBarraPix:hover,
    .bg-emerald-600:hover:not(:disabled) {
      background-color: var(--cor-primaria-hover) !important;
    }

    .bg-sky-600 {
      background-color: var(--cor-destaque) !important;
      color: var(--cor-destaque-texto) !important;
    }

    .bg-sky-600:hover:not(:disabled) {
      background-color: var(--cor-destaque-hover) !important;
    }

    header .text-sky-400,
    h3.text-sky-400,
    .tema-texto-destaque {
      color: var(--cor-destaque) !important;
    }

    /* Mantém o fundo consistente mesmo com preenchimento automático do navegador */
    input:-webkit-autofill,
    input:-webkit-autofill:hover,
    input:-webkit-autofill:focus {
      -webkit-box-shadow: 0 0 0 1000px var(--cor-input) inset !important;
      -webkit-text-fill-color: var(--cor-texto-titulo) !important;
      caret-color: var(--cor-texto-titulo);
    }

    /* Ícones nativos de calendário e relógio visíveis conforme o tema */
    input[type="date"]::-webkit-calendar-picker-indicator,
    input[type="time"]::-webkit-calendar-picker-indicator {
      filter: invert(0.92);
      cursor: pointer;
    }

    html[data-tema-claro="true"] input[type="date"]::-webkit-calendar-picker-indicator,
    html[data-tema-claro="true"] input[type="time"]::-webkit-calendar-picker-indicator {
      filter: none;
    }

    /* Estilo limpo para seletores de cor nativos */
    input[type="color"] {
      -webkit-appearance: none;
      appearance: none;
      border: 1px solid #334155;
      border-radius: 10px;
      padding: 2px;
      background: transparent;
      cursor: pointer;
    }

    input[type="color"]::-webkit-color-swatch-wrapper {
      padding: 0;
    }

    input[type="color"]::-webkit-color-swatch {
      border: none;
      border-radius: 7px;
    }

    /* Ajustes automáticos para o modo Claro Limpo com alto contraste */
    html[data-tema-claro="true"] {
      --cor-input: #ffffff;
      --cor-superficie: #ffffff;
      --cor-texto: #1e293b;
      --cor-texto-titulo: #0f172a;
      --cor-texto-sec: #475569;
      --cor-borda: #cbd5e1;
      --cor-borda-forte: #94a3b8;
    }

    html[data-tema-claro="true"] header h1,
    html[data-tema-claro="true"] .text-white:not(.bg-emerald-600):not(.bg-sky-600):not(.bg-teal-600):not(.bg-rose-600):not(.bg-indigo-600):not(.bg-amber-600):not(#btnBarraVoltar):not(#btnBarraPix):not(:disabled),
    html[data-tema-claro="true"] .text-slate-50,
    html[data-tema-claro="true"] .text-slate-100 {
      color: #0f172a !important;
    }

    /* Contraste claro e legível para botões desabilitados no modo Claro Limpo */
    html[data-tema-claro="true"] button:disabled {
      background-color: #cbd5e1 !important;
      color: #475569 !important;
      border-color: #94a3b8 !important;
    }

    html[data-tema-claro="true"] button:disabled span {
      color: #475569 !important;
    }

    html[data-tema-claro="true"] .bg-emerald-600:not(:disabled),
    html[data-tema-claro="true"] .bg-emerald-600:not(:disabled) span,
    html[data-tema-claro="true"] #btnBarraVoltar,
    html[data-tema-claro="true"] #btnBarraVoltar span,
    html[data-tema-claro="true"] #btnBarraPix,
    html[data-tema-claro="true"] #btnBarraPix span {
      color: var(--cor-primaria-texto) !important;
    }

    html[data-tema-claro="true"] .bg-sky-600:not(:disabled),
    html[data-tema-claro="true"] .bg-sky-600:not(:disabled) span {
      color: var(--cor-destaque-texto) !important;
    }

    html[data-tema-claro="true"] .bg-teal-600:not(:disabled),
    html[data-tema-claro="true"] .bg-teal-600:not(:disabled) span,
    html[data-tema-claro="true"] .bg-rose-600:not(:disabled),
    html[data-tema-claro="true"] .bg-indigo-600:not(:disabled),
    html[data-tema-claro="true"] .bg-amber-600:not(:disabled) {
      color: #ffffff !important;
    }

    html[data-tema-claro="true"] .text-slate-200 { color: #1e293b !important; }
    html[data-tema-claro="true"] .text-slate-300 { color: #334155 !important; }
    html[data-tema-claro="true"] .text-slate-400 { color: #475569 !important; }
    html[data-tema-claro="true"] .text-slate-500 { color: #64748b !important; }
    html[data-tema-claro="true"] .text-emerald-200,
    html[data-tema-claro="true"] .text-emerald-300,
    html[data-tema-claro="true"] .text-emerald-400 { color: #047857 !important; }
    html[data-tema-claro="true"] .text-sky-200,
    html[data-tema-claro="true"] .text-sky-300 { color: #0369a1 !important; }
    html[data-tema-claro="true"] .text-amber-200,
    html[data-tema-claro="true"] .text-amber-300 { color: #b45309 !important; }
    html[data-tema-claro="true"] .text-rose-200,
    html[data-tema-claro="true"] .text-rose-300,
    html[data-tema-claro="true"] .text-rose-400 { color: #be123c !important; }
    html[data-tema-claro="true"] .text-indigo-300 { color: #4338ca !important; }
    html[data-tema-claro="true"] .text-teal-300 { color: #0f766e !important; }

    html[data-tema-claro="true"] input:not(.campo-cep-bloqueado):not([type="color"]):not([type="checkbox"]),
    html[data-tema-claro="true"] select,
    html[data-tema-claro="true"] textarea {
      background-color: #ffffff !important;
      color: #0f172a !important;
      border-color: #cbd5e1 !important;
    }

    html[data-tema-claro="true"] input[type="color"] {
      border-color: #94a3b8 !important;
    }

    html[data-tema-claro="true"] .bg-slate-950:not(body):not(main),
    html[data-tema-claro="true"] .bg-slate-950\/40,
    html[data-tema-claro="true"] .bg-slate-900,
    html[data-tema-claro="true"] .bg-slate-900\/35,
    html[data-tema-claro="true"] .bg-slate-900\/40,
    html[data-tema-claro="true"] .bg-slate-900\/45,
    html[data-tema-claro="true"] .bg-slate-900\/50,
    html[data-tema-claro="true"] .bg-slate-900\/70 {
      background-color: #ffffff !important;
    }

    html[data-tema-claro="true"] .bg-sky-950\/20,
    html[data-tema-claro="true"] .bg-sky-950\/25,
    html[data-tema-claro="true"] .bg-sky-950\/30,
    html[data-tema-claro="true"] .bg-sky-950\/35 {
      background-color: #e0f2fe !important;
    }

    html[data-tema-claro="true"] .bg-emerald-950,
    html[data-tema-claro="true"] .bg-emerald-950\/20,
    html[data-tema-claro="true"] .bg-emerald-950\/25,
    html[data-tema-claro="true"] .bg-emerald-950\/30 {
      background-color: #ecfdf5 !important;
    }

    html[data-tema-claro="true"] .bg-amber-950\/15,
    html[data-tema-claro="true"] .bg-amber-950\/20,
    html[data-tema-claro="true"] .bg-amber-950\/25 {
      background-color: #fffbeb !important;
    }

    html[data-tema-claro="true"] .bg-rose-950,
    html[data-tema-claro="true"] .bg-rose-950\/20 {
      background-color: #fff1f2 !important;
    }

    html[data-tema-claro="true"] .bg-slate-800 {
      background-color: #e2e8f0 !important;
    }

    html[data-tema-claro="true"] .border-slate-800,
    html[data-tema-claro="true"] .border-slate-800\/80,
    html[data-tema-claro="true"] .border-slate-800\/90,
    html[data-tema-claro="true"] .border-slate-700,
    html[data-tema-claro="true"] .border-slate-700\/70,
    html[data-tema-claro="true"] .border-slate-700\/80,
    html[data-tema-claro="true"] .divide-slate-800\/90 > :not([hidden]) ~ :not([hidden]) {
      border-color: #cbd5e1 !important;
    }

    html[data-tema-claro="true"] #modalAdminAuth .tema-modal-card,
    html[data-tema-claro="true"] #modalAdminPainel .tema-modal-card {
      background-color: #ffffff !important;
      border-color: #cbd5e1 !important;
      color: #0f172a !important;
    }

    /* Garante alto contraste das notificações (Toast) no modo claro */
    html[data-tema-claro="true"] #toastNotificacao {
      box-shadow: 0 10px 25px rgba(15, 23, 42, 0.18);
    }

    html[data-tema-claro="true"] #toastNotificacao.bg-emerald-950\/95 {
      background-color: #ecfdf5 !important;
      border-color: #10b981 !important;
    }

    html[data-tema-claro="true"] #toastNotificacao.bg-rose-950\/95 {
      background-color: #fff1f2 !important;
      border-color: #f43f5e !important;
    }

    html[data-tema-claro="true"] #toastNotificacao.bg-amber-950\/95 {
      background-color: #fffbeb !important;
      border-color: #f59e0b !important;
    }

    html[data-tema-claro="true"] #toastNotificacao.bg-slate-900\/95 {
      background-color: #f0f9ff !important;
      border-color: #0284c7 !important;
    }

    /* Animação suave de entrada ao trocar de tela ou etapa */
    .tela-fade {
      animation: fadeSlide 0.18s ease;
    }

    @keyframes fadeSlide {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Ajuste fluido da área do QR Code sem quebrar leitura pela câmera */
    #qrcodePix img,
    #qrcodePix canvas {
      margin: 0 auto !important;
      display: block !important;
      max-width: 100% !important;
      height: auto !important;
      border-radius: 8px;
    }

    /* Mantém os campos automáticos do Código de Endereçamento Postal (CEP) legíveis e bloqueados inclusive no iPhone */
    input.campo-cep-bloqueado,
    input.campo-cep-bloqueado:disabled,
    input.campo-cep-bloqueado[readonly] {
      opacity: 1 !important;
      -webkit-text-fill-color: #e2e8f0 !important;
      color: #e2e8f0 !important;
      background-color: #0f172a !important;
      cursor: not-allowed !important;
    }

    input.campo-cep-bloqueado::placeholder {
      -webkit-text-fill-color: #64748b !important;
      color: #64748b !important;
    }

    html[data-tema-claro="true"] input.campo-cep-bloqueado,
    html[data-tema-claro="true"] input.campo-cep-bloqueado:disabled,
    html[data-tema-claro="true"] input.campo-cep-bloqueado[readonly] {
      -webkit-text-fill-color: #0f172a !important;
      color: #0f172a !important;
      background-color: #e2e8f0 !important;
    }

    html[data-tema-claro="true"] input.campo-cep-bloqueado::placeholder {
      -webkit-text-fill-color: #64748b !important;
      color: #64748b !important;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex flex-col">

  <!-- ================= CABEÇALHO FIXO (FOTO + NOME EM MINÚSCULO) ================= -->
  <header class="tema-header sticky top-0 z-30 bg-slate-900/95 backdrop-blur border-b border-slate-800 w-full">
    <div class="w-full max-w-3xl mx-auto px-4 sm:px-6 py-3 flex items-center gap-3.5">
      <div
        onclick="aoTocarFotoPerfilAdmin()"
        title="marcondes mão na obra"
        class="tema-foto-borda w-12 h-12 rounded-full overflow-hidden border-2 border-yellow-400/90 bg-sky-950 flex items-center justify-center shrink-0 shadow-md select-none cursor-pointer touch-manipulation"
      >
        <img
          id="imgPerfilHeader"
          src="https://drive.google.com/thumbnail?id=1Ud1ZYFVx4IPOOvrApPGtq0IUvCE3H4IB&sz=w300"
          alt="marcondes mão na obra"
          referrerpolicy="no-referrer"
          onerror="window.aoFalharFotoPerfil && window.aoFalharFotoPerfil(this)"
          class="w-full h-full object-cover"
        />
        <span id="fallbackPerfilHeader" class="hidden text-xs font-extrabold tracking-tight text-yellow-300">MMO</span>
      </div>

      <div class="min-w-0 flex-1">
        <h1 class="text-base sm:text-lg font-extrabold text-white leading-tight truncate lowercase">
          marcondes mão na obra
        </h1>
        <p class="text-xs sm:text-sm font-medium text-sky-400 leading-tight truncate lowercase">
          suporte de pagamentos
        </p>
      </div>
    </div>
  </header>

  <!-- ================= CONTEÚDO PRINCIPAL ================= -->
  <main class="flex-1 w-full bg-slate-950 pb-28">
    <div class="w-full max-w-3xl mx-auto px-4 sm:px-6 pt-5 sm:pt-7">

      <!-- ================= TELA 01: MENU PRINCIPAL ================= -->
      <section id="telaMenu" class="tela tela-fade w-full">
        <p class="text-sm text-slate-400 mb-3">Escolha uma opção para continuar:</p>

        <div class="divide-y divide-slate-800/90 border-t border-b border-slate-800/90">
          <!-- Opção: Pagamento à Vista -->
          <button
            type="button"
            onclick="iniciarPagamento('AVISTA')"
            class="w-full text-left py-4 sm:py-5 hover:bg-slate-900/50 active:bg-slate-900/80 flex items-center gap-4 transition cursor-pointer px-1"
          >
            <div class="w-12 h-12 rounded-2xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-2xl shrink-0">
              💵
            </div>
            <div class="flex-1 min-w-0">
              <strong class="block text-base font-bold text-slate-50">Pagamento à Vista</strong>
              <small class="text-xs sm:text-sm text-slate-400">Pix à vista sem juros, contrato completo e QR Code</small>
            </div>
            <span class="text-slate-500 text-2xl font-light pr-1">›</span>
          </button>

          <!-- Opção: Pagamento Parcelado -->
          <button
            type="button"
            onclick="iniciarPagamento('PARCELADO')"
            class="w-full text-left py-4 sm:py-5 hover:bg-slate-900/50 active:bg-slate-900/80 flex items-center gap-4 transition cursor-pointer px-1"
          >
            <div class="w-12 h-12 rounded-2xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-2xl shrink-0">
              📆
            </div>
            <div class="flex-1 min-w-0">
              <strong class="block text-base font-bold text-slate-50">Pagamento Parcelado</strong>
              <small id="subtituloMenuParcelado" class="text-xs sm:text-sm text-slate-400">De 02 até 06 parcelas com escolha de vencimento e contrato completo</small>
            </div>
            <span class="text-slate-500 text-2xl font-light pr-1">›</span>
          </button>

          <!-- Opção: Contrato / Histórico -->
          <button
            type="button"
            onclick="iniciarContrato()"
            class="w-full text-left py-4 sm:py-5 hover:bg-slate-900/50 active:bg-slate-900/80 flex items-center gap-4 transition cursor-pointer px-1"
          >
            <div class="w-12 h-12 rounded-2xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-2xl shrink-0">
              📄
            </div>
            <div class="flex-1 min-w-0">
              <strong class="block text-base font-bold text-slate-50">Contrato / Histórico</strong>
              <small class="text-xs sm:text-sm text-slate-400">Parcelas e contratos separados por e-mail</small>
            </div>
            <span class="text-slate-500 text-2xl font-light pr-1">›</span>
          </button>

          <!-- Opção: Pré-Cadastro -->
          <button
            type="button"
            onclick="abrirCadastro('MENU')"
            class="w-full text-left py-4 sm:py-5 hover:bg-slate-900/50 active:bg-slate-900/80 flex items-center gap-4 transition cursor-pointer px-1"
          >
            <div class="w-12 h-12 rounded-2xl bg-indigo-500/15 border border-indigo-500/30 flex items-center justify-center text-2xl shrink-0">
              📝
            </div>
            <div class="flex-1 min-w-0">
              <strong class="block text-base font-bold text-slate-50">Pré-Cadastro</strong>
              <small class="text-xs sm:text-sm text-slate-400">Cadastrar cliente diretamente na nuvem</small>
            </div>
            <span class="text-slate-500 text-2xl font-light pr-1">›</span>
          </button>

          <!-- Opção: Enviar Comprovante -->
          <button
            type="button"
            onclick="iniciarEnvioComprovante('MENU')"
            class="w-full text-left py-4 sm:py-5 hover:bg-slate-900/50 active:bg-slate-900/80 flex items-center gap-4 transition cursor-pointer px-1"
          >
            <div class="w-12 h-12 rounded-2xl bg-teal-500/15 border border-teal-500/30 flex items-center justify-center text-2xl shrink-0">
              📎
            </div>
            <div class="flex-1 min-w-0">
              <strong class="block text-base font-bold text-slate-50">Enviar Comprovante</strong>
              <small class="text-xs sm:text-sm text-slate-400">Envie seu comprovante de pagamento</small>
            </div>
            <span class="text-slate-500 text-2xl font-light pr-1">›</span>
          </button>
        </div>

        <!-- Botão do WhatsApp exatamente no local original da tela inicial -->
        <div id="areaRedesSociais" class="mt-8"></div>
      </section>

      <!-- ================= TELA 02: CADASTRO DE CLIENTE DIVIDIDO EM 04 ETAPAS ================= -->
      <section id="telaCadastro" class="tela hidden tela-fade w-full space-y-5">

        <!-- Barra de progresso -->
        <div class="space-y-2">
          <div class="flex items-center justify-between gap-2">
            <span id="cadBadgeEtapa" class="inline-block bg-indigo-600/20 text-indigo-300 border border-indigo-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full">
              Etapa 01 de 04 — Seus dados
            </span>
            <span id="cadTextoProgresso" class="text-[11px] font-semibold text-slate-400">
              01 de 04
            </span>
          </div>
          <div class="grid grid-cols-4 gap-1.5">
            <div id="cadBarra1" class="h-1.5 rounded-full bg-indigo-500 transition-colors"></div>
            <div id="cadBarra2" class="h-1.5 rounded-full bg-slate-800 transition-colors"></div>
            <div id="cadBarra3" class="h-1.5 rounded-full bg-slate-800 transition-colors"></div>
            <div id="cadBarra4" class="h-1.5 rounded-full bg-slate-800 transition-colors"></div>
          </div>
        </div>

        <p id="msgOrigemCadastro" class="hidden text-xs sm:text-sm text-amber-300 leading-relaxed"></p>

        <!-- ===== ETAPA 01 DE 04: DADOS PESSOAIS ===== -->
        <div id="cadPasso1" class="tela-fade space-y-4">
          <div>
            <span id="cadBadgeIdCliente" class="hidden inline-block mb-2 bg-emerald-600/20 text-emerald-300 border border-emerald-500/40 text-xs font-bold px-3 py-0.5 rounded-full font-mono"></span>
            <h2 id="tituloCadastro" class="text-xl font-extrabold text-slate-50">📝 Informe seus dados</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1">
              Preencha suas informações pessoais (nome e sobrenome) para avançar para o tipo do local e o endereço completo.
            </p>
          </div>

          <div id="cadAvisoEnderecoAnterior" class="hidden rounded-xl border border-sky-500/40 bg-sky-950/25 p-3.5 text-xs text-slate-200 leading-relaxed">
            <strong class="block text-sky-300 mb-0.5">Atualizar endereço pelo Código de Endereçamento Postal (CEP)</strong>
            <span id="cadTextoEnderecoAnterior" class="block text-slate-300"></span>
            <span class="block text-slate-400 mt-1">Ao continuar, você confirmará o endereço detalhado pelo tipo do local e pelo Código de Endereçamento Postal (CEP).</span>
          </div>

          <div class="space-y-4">
            <div>
              <label for="cadNome" class="block text-xs font-medium text-slate-400 mb-1.5">Nome completo *</label>
              <input
                id="cadNome"
                type="text"
                autocomplete="name"
                placeholder="Digite seu nome completo"
                oninput="limparErroCad(1);"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadCpf" class="block text-xs font-medium text-slate-400 mb-1.5">Cadastro de Pessoas Físicas (CPF) * (11 números)</label>
              <input
                id="cadCpf"
                type="text"
                inputmode="numeric"
                maxlength="14"
                placeholder="000.000.000-00"
                oninput="mascaraCPF(this); limparErroCad(1);"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadTelefone" class="block text-xs font-medium text-slate-400 mb-1.5">Telefone * (código de área + número)</label>
              <input
                id="cadTelefone"
                type="tel"
                inputmode="numeric"
                maxlength="15"
                autocomplete="tel"
                placeholder="(00) 00000-0000"
                oninput="mascaraTelefone(this); limparErroCad(1);"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadEmail" class="block text-xs font-medium text-slate-400 mb-1.5">E-mail *</label>
              <input
                id="cadEmail"
                type="email"
                autocomplete="email"
                autocapitalize="none"
                spellcheck="false"
                placeholder="cliente@email.com"
                oninput="limparErroCad(1);"
                onkeydown="if(event.key==='Enter'){ event.preventDefault(); avancarCadastroDados(); }"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>
          </div>

          <div id="erroCad1" class="text-sm text-rose-400 font-medium"></div>

          <button
            type="button"
            onclick="avancarCadastroDados()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Continuar para o tipo do local →
          </button>
        </div>

        <!-- ===== ETAPA 02 DE 04: TIPO DO LOCAL (07 OPÇÕES, SEM "OUTRO LOCAL") ===== -->
        <div id="cadPasso2" class="hidden tela-fade space-y-4">
          <div>
            <h2 class="text-xl font-extrabold text-slate-50">📍 Qual é o tipo do local?</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1">
              Toque na opção correspondente para adaptarmos os campos do seu endereço.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <button
              id="btnTipoCasa"
              type="button"
              onclick="selecionarTipoEndereco('CASA')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🏠</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Casa</strong>
                <small class="text-xs text-slate-400">Residência com número</small>
              </span>
            </button>

            <button
              id="btnTipoApartamento"
              type="button"
              onclick="selecionarTipoEndereco('APARTAMENTO')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🏢</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Apartamento</strong>
                <small class="text-xs text-slate-400">Condomínio, número, torre e apartamento</small>
              </span>
            </button>

            <button
              id="btnTipoLanchonete"
              type="button"
              onclick="selecionarTipoEndereco('LANCHONETE')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🍔</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Lanchonete</strong>
                <small class="text-xs text-slate-400">Endereço comercial com número</small>
              </span>
            </button>

            <button
              id="btnTipoRestaurante"
              type="button"
              onclick="selecionarTipoEndereco('RESTAURANTE')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🍽️</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Restaurante</strong>
                <small class="text-xs text-slate-400">Endereço comercial com número</small>
              </span>
            </button>

            <button
              id="btnTipoLoja"
              type="button"
              onclick="selecionarTipoEndereco('LOJA')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🏪</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Loja / Comércio</strong>
                <small class="text-xs text-slate-400">Endereço comercial com número</small>
              </span>
            </button>

            <button
              id="btnTipoEmpresa"
              type="button"
              onclick="selecionarTipoEndereco('EMPRESA')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer"
            >
              <span class="text-2xl shrink-0">🏛️</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Empresa / Sala</strong>
                <small class="text-xs text-slate-400">Endereço comercial com número</small>
              </span>
            </button>

            <button
              id="btnTipoObra"
              type="button"
              onclick="selecionarTipoEndereco('OBRA')"
              class="cad-tipo-btn w-full text-left rounded-2xl border border-slate-700 bg-slate-900/50 hover:border-sky-400 active:scale-[0.99] p-4 flex items-center gap-3.5 transition cursor-pointer sm:col-span-2"
            >
              <span class="text-2xl shrink-0">🏗️</span>
              <span class="min-w-0">
                <strong class="block text-base font-bold text-slate-50">Obra / Terreno</strong>
                <small class="text-xs text-slate-400">Número ou sem número</small>
              </span>
            </button>
          </div>
        </div>

        <!-- ===== ETAPA 03 DE 04: BUSCA AUTOMÁTICA POR CÓDIGO DE ENDEREÇAMENTO POSTAL (CEP) ===== -->
        <div id="cadPasso3" class="hidden tela-fade space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span id="cadPillTipoEscolhido" class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-sky-500/15 border border-sky-500/35 text-xs font-bold text-sky-300"></span>
            <button
              type="button"
              onclick="mostrarPassoCadastro(2)"
              class="py-1 px-2.5 rounded-lg border border-slate-700 hover:border-sky-400 text-[11px] font-semibold text-slate-300 transition cursor-pointer"
            >
              Trocar tipo
            </button>
          </div>

          <div>
            <h2 class="text-xl font-extrabold text-slate-50">📮 Informe o Código de Endereçamento Postal (CEP)</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1 leading-relaxed">
              Ao digitar os 08 números do Código de Endereçamento Postal (CEP), buscamos automaticamente os dados e avançamos para o próximo passo. Os campos abaixo ficam sempre bloqueados para evitar edição manual.
            </p>
          </div>

          <div>
            <label for="cadCep" class="block text-xs font-medium text-slate-400 mb-1.5">Código de Endereçamento Postal (CEP) * (08 números)</label>
            <input
              id="cadCep"
              type="text"
              inputmode="numeric"
              maxlength="9"
              autocomplete="postal-code"
              placeholder="00000-000"
              oninput="mascaraCEP(this); aoDigitarCep();"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); buscarCepCadastro(false); }"
              class="w-full px-4 py-4 rounded-xl border border-slate-700 bg-slate-950 text-emerald-400 text-2xl font-extrabold tracking-widest text-center focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
            />
          </div>

          <!-- Prévia sempre bloqueada (readonly e disabled antes e depois da consulta) -->
          <div class="rounded-2xl border border-slate-800 bg-slate-900/40 p-4 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">🔒 Preenchimento automático (bloqueado)</span>
              <span id="statusBuscaCep" class="text-[11px] font-semibold text-sky-300"></span>
            </div>

            <div>
              <label for="cadCepPreviewLogradouro" class="block text-[11px] font-medium text-slate-400 mb-1">Logradouro</label>
              <input
                id="cadCepPreviewLogradouro"
                type="text"
                readonly
                disabled
                placeholder="Preenchido automaticamente pelo Código de Endereçamento Postal (CEP)"
                class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
              />
            </div>

            <div>
              <label for="cadCepPreviewBairro" class="block text-[11px] font-medium text-slate-400 mb-1">Bairro</label>
              <input
                id="cadCepPreviewBairro"
                type="text"
                readonly
                disabled
                placeholder="Preenchido automaticamente pelo Código de Endereçamento Postal (CEP)"
                class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
              />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="cadCepPreviewCidade" class="block text-[11px] font-medium text-slate-400 mb-1">Cidade</label>
                <input
                  id="cadCepPreviewCidade"
                  type="text"
                  readonly
                  disabled
                  placeholder="Preenchido automaticamente"
                  class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                />
              </div>
              <div>
                <label for="cadCepPreviewUf" class="block text-[11px] font-medium text-slate-400 mb-1">Estado</label>
                <input
                  id="cadCepPreviewUf"
                  type="text"
                  readonly
                  disabled
                  placeholder="Preenchido automaticamente"
                  class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                />
              </div>
            </div>
          </div>

          <div id="erroCad3" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnBuscarCep"
            type="button"
            onclick="buscarCepCadastro(false)"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Buscar Código de Endereçamento Postal (CEP) e continuar →
          </button>
        </div>

        <!-- ===== ETAPA 04 DE 04: ENDEREÇO VINCULADO AO CEP (BLOQUEADO) + CAMPOS OBRIGATÓRIOS DO LOCAL ===== -->
        <div id="cadPasso4" class="hidden tela-fade space-y-5">
          <div>
            <h2 id="cadTituloPasso4" class="text-xl font-extrabold text-slate-50">🏠 Complete o endereço</h2>
            <p id="cadSubtituloPasso4" class="text-xs sm:text-sm text-slate-400 mt-1">
              Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e preencha somente os campos abaixo.
            </p>
          </div>

          <!-- Campos vinculados ao CEP: sempre bloqueados (readonly e disabled), sem opção de edição manual -->
          <div class="rounded-2xl border border-sky-500/40 bg-sky-950/20 p-4 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="min-w-0">
                <span class="block text-[11px] font-bold uppercase tracking-wider text-sky-300">🔒 Endereço vinculado ao Código de Endereçamento Postal (CEP)</span>
                <span id="cadResumoTipoCep" class="block text-xs text-emerald-300 font-semibold mt-0.5"></span>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <button
                  type="button"
                  onclick="mostrarPassoCadastro(2)"
                  class="py-1 px-2.5 rounded-lg border border-slate-600 hover:border-sky-400 text-[11px] font-semibold text-slate-200 transition cursor-pointer"
                >
                  Trocar tipo
                </button>
                <button
                  type="button"
                  onclick="mostrarPassoCadastro(3)"
                  class="py-1 px-2.5 rounded-lg border border-sky-500/50 hover:border-sky-400 text-[11px] font-semibold text-sky-300 transition cursor-pointer"
                >
                  Trocar CEP
                </button>
              </div>
            </div>

            <div class="space-y-3">
              <div>
                <label for="cadCepLogradouro" class="block text-[11px] font-medium text-slate-400 mb-1">Logradouro (bloqueado)</label>
                <input
                  id="cadCepLogradouro"
                  type="text"
                  readonly
                  disabled
                  placeholder="Logradouro"
                  class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                />
              </div>

              <div>
                <label for="cadCepBairro" class="block text-[11px] font-medium text-slate-400 mb-1">Bairro (bloqueado)</label>
                <input
                  id="cadCepBairro"
                  type="text"
                  readonly
                  disabled
                  placeholder="Bairro"
                  class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="cadCepCidade" class="block text-[11px] font-medium text-slate-400 mb-1">Cidade (bloqueado)</label>
                  <input
                    id="cadCepCidade"
                    type="text"
                    readonly
                    disabled
                    placeholder="Cidade"
                    class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                  />
                </div>
                <div>
                  <label for="cadCepUf" class="block text-[11px] font-medium text-slate-400 mb-1">Estado (bloqueado)</label>
                  <input
                    id="cadCepUf"
                    type="text"
                    readonly
                    disabled
                    placeholder="Estado"
                    class="campo-cep-bloqueado w-full px-3 py-2.5 rounded-xl border border-slate-800 text-sm"
                  />
                </div>
              </div>
            </div>

            <p id="cadAvisoCepGeral" class="hidden text-[11px] text-amber-300 leading-relaxed pt-1">
              Este é um Código de Endereçamento Postal (CEP) geral de cidade (sem logradouro ou bairro fixo). Informe o logradouro e o bairro abaixo.
            </p>
          </div>

          <!-- GRUPO: APARTAMENTO (somente campos obrigatórios) -->
          <div id="cadCamposApartamento" class="hidden space-y-4">
            <div>
              <label for="cadAptoNomeCondominio" class="block text-xs font-medium text-slate-400 mb-1.5">Nome do condomínio *</label>
              <input
                id="cadAptoNomeCondominio"
                type="text"
                placeholder="Exemplo: Residencial Bela Vista"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadAptoNumeroCondominio" class="block text-xs font-medium text-slate-400 mb-1.5">Número do condomínio *</label>
              <input
                id="cadAptoNumeroCondominio"
                type="text"
                placeholder="Exemplo: 05 ou 500"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadAptoTorre" class="block text-xs font-medium text-slate-400 mb-1.5">Torre *</label>
              <input
                id="cadAptoTorre"
                type="text"
                placeholder="Exemplo: 02, A ou Bloco 02"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <div>
              <label for="cadAptoNumero" class="block text-xs font-medium text-slate-400 mb-1.5">Apartamento *</label>
              <input
                id="cadAptoNumero"
                type="text"
                placeholder="Exemplo: 05, 12 ou 104"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <!-- Exibido somente como campo obrigatório quando o CEP for geral (sem logradouro ou bairro) -->
            <div id="cadAptoComplementoWrap" class="hidden">
              <label for="cadAptoComplemento" class="block text-xs font-medium text-amber-300 mb-1.5">Logradouro e bairro *</label>
              <input
                id="cadAptoComplemento"
                type="text"
                placeholder="Exemplo: Rua das Flores, Bairro Centro"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-amber-500/70 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>
          </div>

          <!-- GRUPO PADRÃO: CASA, LANCHONETE, RESTAURANTE, LOJA, EMPRESA, OBRA (somente campos obrigatórios) -->
          <div id="cadCamposPadrao" class="hidden space-y-4">
            <div>
              <div class="flex items-center justify-between gap-2 mb-1.5">
                <label id="cadLabelNumeroPadrao" for="cadPadraoNumero" class="block text-xs font-medium text-slate-400">Número *</label>
                <button
                  type="button"
                  onclick="marcarSemNumero()"
                  class="py-1 px-2.5 rounded-lg border border-slate-600 hover:border-sky-400 text-[11px] font-semibold text-slate-300 cursor-pointer transition"
                >
                  Sem número
                </button>
              </div>
              <input
                id="cadPadraoNumero"
                type="text"
                placeholder="Exemplo: 05, 123 ou Sem número"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>

            <!-- Exibido somente como campo obrigatório quando o CEP for geral (sem logradouro ou bairro) -->
            <div id="cadPadraoComplementoWrap" class="hidden">
              <label for="cadPadraoComplemento" class="block text-xs font-medium text-amber-300 mb-1.5">Logradouro e bairro *</label>
              <input
                id="cadPadraoComplemento"
                type="text"
                placeholder="Exemplo: Rua das Flores, Bairro Centro"
                oninput="limparErroCad(4); atualizarPreviaEnderecoFinal();"
                onblur="formatarCampoEnderecoComZero(this); atualizarPreviaEnderecoFinal();"
                class="w-full px-3.5 py-3.5 rounded-xl border border-amber-500/70 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>
          </div>

          <!-- Prévia detalhada do endereço final que aparecerá no contrato -->
          <div id="cadPreviaEnderecoWrap" class="hidden rounded-xl border border-emerald-500/35 bg-emerald-950/20 p-3.5 space-y-1">
            <span class="block text-[11px] font-bold uppercase tracking-wider text-emerald-300">Endereço final completo que irá para o contrato</span>
            <p id="cadPreviaEnderecoTexto" class="text-xs sm:text-sm text-slate-100 leading-relaxed"></p>
          </div>

          <div id="erroCad4" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnSalvarCadastro"
            type="button"
            onclick="salvarCadastro()"
            class="w-full py-4 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Salvar Cadastro e Continuar →
          </button>
        </div>
      </section>

      <!-- ================= TELA 03: PAGAMENTO (À VISTA / PARCELADO) ================= -->
      <section id="telaPagamento" class="tela hidden tela-fade w-full">

        <!-- PASSO 01: VERIFICAÇÃO DIRETA POR E-MAIL NA NUVEM -->
        <div id="pagPasso1" class="space-y-4">
          <div>
            <span id="badgeModoPag" class="inline-block bg-sky-600/20 text-sky-300 border border-sky-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Passo 01 — Verificação de cadastro
            </span>
            <h2 id="tituloPagPasso1" class="text-xl font-extrabold text-slate-50">👤 Informe seu e-mail cadastrado</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1 leading-relaxed">
              Se você já tem cadastro na nuvem, puxamos todos os seus dados automaticamente e pulamos direto para o valor e parcelamento. Se não for cliente, abrimos seu cadastro rápido.
            </p>
          </div>

          <div id="pagAtalhoUltimoCliente" class="hidden rounded-xl border border-emerald-500/40 bg-emerald-950/20 p-3.5 flex-wrap items-center justify-between gap-3">
            <div class="min-w-0">
              <span class="block text-[11px] font-bold uppercase tracking-wider text-emerald-300">Cliente identificado neste aparelho</span>
              <strong id="pagUltimoNome" class="block text-sm text-slate-100 truncate mt-0.5"></strong>
              <span id="pagUltimoEmail" class="block text-xs text-slate-400 truncate"></span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button
                type="button"
                onclick="limparUltimoClienteAtivo()"
                class="py-2 px-2.5 rounded-lg border border-slate-600 hover:border-rose-400 text-slate-300 hover:text-rose-300 text-[11px] font-semibold transition cursor-pointer"
              >
                Não sou eu
              </button>
              <button
                type="button"
                onclick="continuarComUltimoClientePag()"
                class="py-2.5 px-3.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition cursor-pointer"
              >
                Continuar →
              </button>
            </div>
          </div>

          <div>
            <label for="buscaEmailPag" class="block text-xs font-medium text-slate-400 mb-1.5">E-mail cadastrado *</label>
            <input
              id="buscaEmailPag"
              type="email"
              autocomplete="email"
              autocapitalize="none"
              spellcheck="false"
              placeholder="cliente@email.com"
              oninput="document.getElementById('erroPag1').textContent = '';"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); verificarEmailPag(); }"
              class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
            />
          </div>

          <div id="erroPag1" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnVerificarEmailPag"
            type="button"
            onclick="verificarEmailPag()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Verificar e continuar →
          </button>

          <button
            type="button"
            onclick="irCadastroPagamento()"
            class="w-full py-3.5 px-4 rounded-xl border border-slate-700 hover:border-indigo-400 text-slate-200 font-semibold text-sm transition cursor-pointer"
          >
            📝 Não tenho cadastro ainda — Cadastrar agora
          </button>
        </div>

        <!-- PASSO 02: VALOR, DATA E HORA DE VENCIMENTO (SEM CAMPOS OPCIONAIS) -->
        <div id="pagPasso2" class="hidden space-y-4">
          <div>
            <span class="inline-block bg-sky-600/20 text-sky-300 border border-sky-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Passo 02 — Valor e vencimento
            </span>
            <h2 id="tituloPagPasso2" class="text-xl font-extrabold text-slate-50">💰 Informe o valor e o vencimento</h2>
          </div>

          <div id="clienteResumoPag" class="rounded-xl border border-sky-500/40 bg-sky-950/25 p-3.5 text-sm leading-relaxed"></div>

          <div>
            <label for="valorServico" class="block text-xs font-medium text-slate-400 mb-1.5">
              Valor (R$) *
            </label>
            <input
              id="valorServico"
              type="text"
              inputmode="numeric"
              placeholder="R$ 0,00"
              oninput="mascaraMoeda(this); document.getElementById('erroPag2').textContent = ''; atualizarResumoValor();"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); confirmarValorPag(); }"
              class="w-full px-4 py-4 rounded-xl border border-slate-700 bg-slate-950 text-emerald-400 text-2xl font-extrabold tracking-wide focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
            />

            <div class="grid grid-cols-4 gap-2 mt-2.5">
              <button
                type="button"
                onclick="somarValorRapido(50)"
                class="py-2 rounded-lg border border-slate-700 hover:border-sky-400 bg-slate-900/50 text-slate-200 text-xs font-bold transition cursor-pointer"
              >
                + R$ 50
              </button>
              <button
                type="button"
                onclick="somarValorRapido(100)"
                class="py-2 rounded-lg border border-slate-700 hover:border-sky-400 bg-slate-900/50 text-slate-200 text-xs font-bold transition cursor-pointer"
              >
                + R$ 100
              </button>
              <button
                type="button"
                onclick="somarValorRapido(500)"
                class="py-2 rounded-lg border border-slate-700 hover:border-sky-400 bg-slate-900/50 text-slate-200 text-xs font-bold transition cursor-pointer"
              >
                + R$ 500
              </button>
              <button
                type="button"
                onclick="limparValorServico()"
                class="py-2 rounded-lg border border-rose-500/40 hover:border-rose-400 bg-slate-900/50 text-rose-300 text-xs font-bold transition cursor-pointer"
              >
                Limpar
              </button>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
            <div>
              <label id="labelDataVenc" for="dataPrimeiraParcela" class="block text-xs font-medium text-amber-300 mb-1.5">
                📅 Data de vencimento (obrigatório) *
              </label>
              <input
                id="dataPrimeiraParcela"
                type="date"
                value=""
                onchange="aoMudarDataHoraVenc()"
                oninput="aoMudarDataHoraVenc()"
                class="w-full px-3.5 py-3.5 rounded-xl border-2 border-amber-500/80 bg-amber-950/15 text-slate-100 text-sm font-semibold focus:outline-none focus:border-sky-500"
              />
            </div>

            <div>
              <label id="labelHoraVenc" for="horaVencimento" class="block text-xs font-medium text-amber-300 mb-1.5">
                ⏰ Hora limite de vencimento (obrigatório) *
              </label>
              <input
                id="horaVencimento"
                type="time"
                value=""
                onchange="aoMudarDataHoraVenc()"
                oninput="aoMudarDataHoraVenc()"
                class="w-full px-3.5 py-3.5 rounded-xl border-2 border-amber-500/80 bg-amber-950/15 text-slate-100 text-sm font-semibold focus:outline-none focus:border-sky-500"
              />
            </div>
          </div>

          <p class="text-xs text-slate-400 leading-relaxed">
            É obrigatório escolher exatamente a data e o horário limite para pagamento antes de prosseguir.
          </p>

          <div id="resumoValor" class="rounded-xl border border-slate-800 bg-slate-900/50 p-4 text-sm leading-relaxed text-slate-300">
            Digite o valor e escolha a data e a hora de vencimento para continuar.
          </div>

          <div id="erroPag2" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnContinuarValor"
            type="button"
            onclick="confirmarValorPag()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Continuar →
          </button>
        </div>

        <!-- PASSO 03 (SOMENTE PARCELADO): OPÇÕES DE 02 ATÉ MÁXIMO CONFIGURADO -->
        <div id="pagPasso3" class="hidden space-y-4">
          <div>
            <span class="inline-block bg-sky-600/20 text-sky-300 border border-sky-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Passo 03 — Parcelamento
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📆 Escolha em quantas parcelas quer pagar</h2>
            <p id="subtituloOpcoesParcelas" class="text-xs sm:text-sm text-slate-400 mt-1">
              Juros de 100% sobre o valor original. Toque na opção desejada para ver todos os detalhes e datas.
            </p>
          </div>

          <div id="opcoesParcelas" class="space-y-3"></div>
        </div>

        <!-- PASSO 04: CONFIRMAÇÃO COMPLETA COM CALENDÁRIO DETALHADO -->
        <div id="pagPasso4" class="hidden space-y-4">
          <div>
            <span id="badgePassoDetalhe" class="inline-block bg-sky-600/20 text-sky-300 border border-sky-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Passo 04 — Confirmação
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">✅ Confira todos os dados e vencimentos</h2>
          </div>

          <div id="detalhamentoCompleto" class="rounded-xl border border-sky-500/40 bg-sky-950/20 p-4 text-sm leading-relaxed space-y-2"></div>

          <button
            type="button"
            onclick="confirmarDetalhamentoPag()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Confirmar e Gerar Contrato →
          </button>
        </div>

        <!-- PASSO FINAL: CONTRATO + ACEITE ELETRÔNICO -->
        <div id="pagPasso5" class="hidden space-y-4">
          <div>
            <span class="inline-block bg-emerald-600/20 text-emerald-300 border border-emerald-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Passo Final — Contrato e Aceite
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📄 Leia e aceite o contrato</h2>
            <p id="subtituloPassoFinal" class="text-xs sm:text-sm text-slate-400 mt-1">
              Logo após aceitar, enviamos o contrato em PDF para o seu e-mail e para a empresa.
            </p>
          </div>

          <div
            id="textoContrato"
            class="w-full max-h-80 overflow-y-auto bg-slate-900/70 border border-slate-700 rounded-xl p-4 text-xs sm:text-sm leading-relaxed text-slate-200 whitespace-pre-wrap"
          ></div>

          <label class="flex items-start gap-3 p-3.5 rounded-xl border border-slate-700 bg-slate-900/50 cursor-pointer">
            <input
              type="checkbox"
              id="aceiteCheck"
              onchange="aoAlternarAceite(this)"
              class="w-5 h-5 mt-0.5 accent-emerald-500 shrink-0 cursor-pointer"
            />
            <span id="labelAceite" class="text-xs sm:text-sm text-slate-100 leading-relaxed">
              Li e aceito todos os termos do contrato acima.
            </span>
          </label>

          <button
            id="btnFinalizar"
            type="button"
            disabled
            onclick="salvarContratoFinal()"
            class="w-full py-4 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] disabled:bg-slate-700 disabled:text-slate-400 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            ✅ Aceitar e Finalizar
          </button>
        </div>
      </section>

      <!-- ================= TELA 03B: CONFIRMAÇÃO DO PARCELAMENTO ================= -->
      <section id="telaContratoConfirmado" class="tela hidden tela-fade w-full space-y-5">
        <div class="text-center space-y-2">
          <span class="inline-block bg-emerald-600/20 text-emerald-300 border border-emerald-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full">
            Parcelamento Confirmado
          </span>
          <h2 class="text-xl sm:text-2xl font-extrabold text-slate-50">
            Contrato registrado com sucesso!
          </h2>
          <p class="text-xs sm:text-sm text-slate-400 max-w-md mx-auto leading-relaxed">
            Seu acordo foi salvo na nuvem. Quando chegar a data de vencimento da parcela, basta pagar via Pix e usar a opção <strong>Enviar Comprovante</strong> no menu inicial.
          </p>
        </div>

        <div id="statusEmailParcelamento" class="rounded-xl border border-slate-700 bg-slate-900/50 p-4 text-sm leading-relaxed"></div>

        <div id="resumoContratoConfirmado" class="rounded-xl border border-sky-500/40 bg-sky-950/20 p-4 text-sm leading-relaxed space-y-2"></div>

        <div class="space-y-3 pt-1">
          <button
            type="button"
            onclick="baixarContratoAtualPdf()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>📥</span>
            <span>Baixar Contrato em PDF</span>
          </button>

          <button
            type="button"
            onclick="compartilharContratoAtual()"
            class="w-full py-3.5 px-4 rounded-xl border border-emerald-500/50 bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-300 font-bold text-sm transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>📲</span>
            <span>Compartilhar Contrato / Resumo no WhatsApp</span>
          </button>

          <button
            id="btnReenviarContratoConfirmado"
            type="button"
            onclick="reenviarContratoAtualPorEmail()"
            class="hidden w-full py-3.5 px-4 rounded-xl border border-amber-500/60 bg-amber-500/10 hover:bg-amber-500/20 text-amber-200 font-bold text-sm transition cursor-pointer"
          >
            🔄 Reenviar contrato por e-mail
          </button>

          <button
            type="button"
            onclick="abrirPixDaPrimeiraParcela()"
            class="w-full py-3.5 px-4 rounded-xl border border-emerald-500/50 bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-300 font-bold text-sm transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>💠</span>
            <span>Ver QR Code e chave Pix da 01ª parcela</span>
          </button>

          <button
            type="button"
            onclick="voltarMenu()"
            class="w-full py-3.5 px-4 rounded-xl border border-slate-700 hover:border-slate-500 text-slate-200 font-semibold text-sm transition cursor-pointer"
          >
            🏠 Voltar ao Início
          </button>
        </div>
      </section>

      <!-- ================= TELA 04: PÁGINA FIXA DO PIX DA EMPRESA ================= -->
      <section id="telaPix" class="tela hidden tela-fade w-full space-y-5">
        <div class="text-center">
          <span class="inline-block bg-emerald-600/20 text-emerald-300 border border-emerald-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
            Pix Oficial da Empresa
          </span>
          <h2 id="tituloTelaPix" class="text-xl font-extrabold text-slate-50">💠 Pagamento via Pix</h2>
          <p id="subtituloTelaPix" class="text-xs sm:text-sm text-slate-400 mt-1">
            Escaneie o QR Code ou copie o código ou chave abaixo para pagar.
          </p>
        </div>

        <div id="pixStatusContratoEmail" class="hidden rounded-xl border border-slate-700 bg-slate-900/50 p-3.5 text-xs sm:text-sm leading-relaxed space-y-2"></div>

        <div id="pixResumoValores" class="rounded-xl border border-sky-500/40 bg-sky-950/25 p-4 text-sm leading-relaxed space-y-1"></div>

        <div class="flex flex-col items-center justify-center space-y-4">
          <div class="bg-white p-4 rounded-2xl shadow-xl border-4 border-emerald-500/70 inline-flex items-center justify-center min-w-[232px] min-h-[232px]">
            <div id="qrcodePix"></div>
          </div>
          <p id="avisoQrOffline" class="hidden text-xs text-amber-300 text-center max-w-xs">
            Não foi possível desenhar a imagem do QR Code sem internet, mas o código Copia e Cola e a chave abaixo funcionam normalmente.
          </p>

          <div class="text-center max-w-lg">
            <span class="block text-[11px] uppercase tracking-wider font-bold text-slate-400">
              Chave Pix da empresa
            </span>
            <strong id="pixChaveDestaque" class="block text-2xl sm:text-3xl font-extrabold tracking-widest text-emerald-400 mt-1 break-all">
              12991301885
            </strong>
            <span id="pixTelefoneLegenda" class="block text-xs text-slate-400 mt-0.5">Telefone: (12) 99130-1885 • marcondes mão na obra</span>
            <span class="block text-[11px] text-slate-400 mt-1.5 leading-relaxed">
              <span class="inline-block whitespace-nowrap">Cadastro Nacional da Pessoa Jurídica (CNPJ):&nbsp;15.602.645/0001-71</span><br />
              <span class="inline-block whitespace-nowrap">Logradouro:&nbsp;Avenida&nbsp;Marechal&nbsp;Deodoro</span> -&nbsp;<span class="inline-block whitespace-nowrap">Número:&nbsp;351</span> -&nbsp;<span class="inline-block whitespace-nowrap">Bairro:&nbsp;Centro</span><br />
              <span class="inline-block whitespace-nowrap">Cidade:&nbsp;Taubaté</span> -&nbsp;<span class="inline-block whitespace-nowrap">Estado:&nbsp;São&nbsp;Paulo</span> -&nbsp;<span class="inline-block whitespace-nowrap">Código&nbsp;de&nbsp;Endereçamento&nbsp;Postal&nbsp;(CEP):&nbsp;12080-000</span>
            </span>
          </div>
        </div>

        <div class="space-y-3 pt-1">
          <button
            id="btnCopiarQr"
            type="button"
            onclick="copiarQrCodePix()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>📋</span>
            <span>Copiar QR Code (Pix Copia e Cola)</span>
          </button>

          <button
            id="btnCopiarChave"
            type="button"
            onclick="copiarChavePixEmpresa()"
            class="w-full py-4 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white font-bold text-sm sm:text-base transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>🔑</span>
            <span>Copiar Chave Pix (12991301885)</span>
          </button>

          <button
            type="button"
            onclick="compartilharPixAtual()"
            class="w-full py-3.5 px-4 rounded-xl border border-sky-500/50 bg-sky-500/10 hover:bg-sky-500/20 text-sky-300 font-bold text-sm transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>📲</span>
            <span>Compartilhar Chave Pix / Resumo no WhatsApp</span>
          </button>

          <button
            id="btnPixBaixarContrato"
            type="button"
            onclick="baixarContratoAtualPdf()"
            class="hidden w-full py-3.5 px-4 rounded-xl border border-sky-500/50 bg-sky-500/10 hover:bg-sky-500/20 text-sky-300 font-bold text-sm transition cursor-pointer items-center justify-center gap-2"
          >
            <span>📥</span>
            <span>Baixar Contrato em PDF</span>
          </button>

          <button
            id="btnPixReenviarContrato"
            type="button"
            onclick="reenviarContratoAtualPorEmail()"
            class="hidden w-full py-3.5 px-4 rounded-xl border border-amber-500/60 bg-amber-500/10 hover:bg-amber-500/20 text-amber-200 font-bold text-sm transition cursor-pointer"
          >
            🔄 Reenviar contrato por e-mail
          </button>

          <button
            id="btnPixEnviarComprovante"
            type="button"
            onclick="iniciarEnvioComprovante('PIX')"
            class="w-full py-3.5 px-4 rounded-xl border border-teal-500/60 bg-teal-500/10 hover:bg-teal-500/20 active:scale-[0.99] text-teal-300 font-bold text-sm transition cursor-pointer flex items-center justify-center gap-2"
          >
            <span>📎</span>
            <span>Já paguei — Enviar Comprovante</span>
          </button>
        </div>
      </section>

      <!-- ================= TELA 05: CONTRATO / HISTÓRICO ================= -->
      <section id="telaContrato" class="tela hidden tela-fade w-full">

        <!-- Passo 01: Busca por e-mail -->
        <div id="conPassoBusca" class="space-y-4">
          <div>
            <span class="inline-block bg-amber-500/20 text-amber-300 border border-amber-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Consulta de Histórico
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📄 Informe seu e-mail cadastrado</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1">
              Consulte suas parcelas, histórico completo de pagamentos e contrato aceito.
            </p>
          </div>

          <div id="conAtalhoUltimoCliente" class="hidden rounded-xl border border-emerald-500/40 bg-emerald-950/20 p-3.5 flex-wrap items-center justify-between gap-3">
            <div class="min-w-0">
              <span class="block text-[11px] font-bold uppercase tracking-wider text-emerald-300">Cliente identificado neste aparelho</span>
              <strong id="conUltimoNome" class="block text-sm text-slate-100 truncate mt-0.5"></strong>
              <span id="conUltimoEmail" class="block text-xs text-slate-400 truncate"></span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button
                type="button"
                onclick="limparUltimoClienteAtivo()"
                class="py-2 px-2.5 rounded-lg border border-slate-600 hover:border-rose-400 text-slate-300 hover:text-rose-300 text-[11px] font-semibold transition cursor-pointer"
              >
                Não sou eu
              </button>
              <button
                type="button"
                onclick="continuarComUltimoClienteContrato()"
                class="py-2.5 px-3.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition cursor-pointer"
              >
                Consultar →
              </button>
            </div>
          </div>

          <div>
            <label for="buscaEmailContrato" class="block text-xs font-medium text-slate-400 mb-1.5">E-mail cadastrado *</label>
            <input
              id="buscaEmailContrato"
              type="email"
              autocomplete="email"
              autocapitalize="none"
              spellcheck="false"
              placeholder="cliente@email.com"
              oninput="document.getElementById('erroConBusca').textContent = '';"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); buscarContratosPorEmail(); }"
              class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
            />
          </div>

          <div id="erroConBusca" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnBuscarContratos"
            type="button"
            onclick="buscarContratosPorEmail()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Buscar Contratos →
          </button>

          <button
            type="button"
            onclick="irCadastroContrato()"
            class="w-full py-3.5 px-4 rounded-xl border border-slate-700 hover:border-indigo-400 text-slate-200 font-semibold text-sm transition cursor-pointer"
          >
            📝 Não tenho cadastro — Cadastrar agora
          </button>
        </div>

        <!-- Passo 02: Lista de contratos do e-mail -->
        <div id="conPassoLista" class="hidden space-y-4">
          <div>
            <span class="inline-block bg-amber-500/20 text-amber-300 border border-amber-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Contratos encontrados
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📋 Seus contratos</h2>
            <p id="conSubtituloLista" class="text-xs sm:text-sm text-slate-400 mt-1 break-all"></p>
          </div>

          <div id="listaContratosEmail" class="space-y-3"></div>
        </div>

        <!-- Passo 03: Opções do contrato selecionado -->
        <div id="conPassoOpcoes" class="hidden space-y-4">
          <div id="conResumoOpcoes" class="space-y-1"></div>

          <div class="space-y-3 pt-1">
            <button
              type="button"
              onclick="abrirAbaContrato('PARCELAS')"
              class="w-full text-left rounded-2xl border border-slate-700 hover:border-emerald-400 active:scale-[0.99] bg-slate-900/50 p-4 sm:p-5 flex items-center gap-4 transition cursor-pointer"
            >
              <div class="w-12 h-12 rounded-2xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-2xl shrink-0">
                📆
              </div>
              <div class="flex-1 min-w-0">
                <strong class="block text-base font-bold text-slate-50">Parcelas e Pagamentos</strong>
                <small class="text-xs sm:text-sm text-slate-400">Situação, atrasos, histórico e botão para pagar via Pix</small>
              </div>
              <span class="text-slate-500 text-2xl font-light pr-1">›</span>
            </button>

            <button
              type="button"
              onclick="abrirAbaContrato('CONTRATO')"
              class="w-full text-left rounded-2xl border border-slate-700 hover:border-sky-400 active:scale-[0.99] bg-slate-900/50 p-4 sm:p-5 flex items-center gap-4 transition cursor-pointer"
            >
              <div class="w-12 h-12 rounded-2xl bg-sky-500/15 border border-sky-500/30 flex items-center justify-center text-2xl shrink-0">
                📄
              </div>
              <div class="flex-1 min-w-0">
                <strong class="block text-base font-bold text-slate-50">Contrato Completo e PDF</strong>
                <small class="text-xs sm:text-sm text-slate-400">Leia todos os termos aceitos e baixe a 2ª via em PDF</small>
              </div>
              <span class="text-slate-500 text-2xl font-light pr-1">›</span>
            </button>
          </div>
        </div>

        <!-- Passo 04A: Detalhamento das parcelas e histórico -->
        <div id="conPassoParcelas" class="hidden space-y-5"></div>

        <!-- Passo 04B: Texto completo do contrato e download em PDF -->
        <div id="conPassoTextoContrato" class="hidden space-y-4"></div>
      </section>

      <!-- ================= TELA 06: ENVIAR COMPROVANTE (SEM CAMPOS OPCIONAIS) ================= -->
      <section id="telaComprovante" class="tela hidden tela-fade w-full">

        <!-- Passo 01: Identificação por e-mail -->
        <div id="compPassoEmail" class="space-y-4">
          <div>
            <span class="inline-block bg-teal-500/20 text-teal-300 border border-teal-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Enviar Comprovante — Passo 01
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📎 Informe seu e-mail cadastrado</h2>
            <p class="text-xs sm:text-sm text-slate-400 mt-1">
              Identifique seu cadastro na nuvem para vincular o comprovante ao seu contrato ou pagamento.
            </p>
          </div>

          <div id="compAtalhoUltimoCliente" class="hidden rounded-xl border border-emerald-500/40 bg-emerald-950/20 p-3.5 flex-wrap items-center justify-between gap-3">
            <div class="min-w-0">
              <span class="block text-[11px] font-bold uppercase tracking-wider text-emerald-300">Cliente identificado neste aparelho</span>
              <strong id="compUltimoNome" class="block text-sm text-slate-100 truncate mt-0.5"></strong>
              <span id="compUltimoEmail" class="block text-xs text-slate-400 truncate"></span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button
                type="button"
                onclick="limparUltimoClienteAtivo()"
                class="py-2 px-2.5 rounded-lg border border-slate-600 hover:border-rose-400 text-slate-300 hover:text-rose-300 text-[11px] font-semibold transition cursor-pointer"
              >
                Não sou eu
              </button>
              <button
                type="button"
                onclick="continuarComUltimoClienteComprovante()"
                class="py-2.5 px-3.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold transition cursor-pointer"
              >
                Continuar →
              </button>
            </div>
          </div>

          <div>
            <label for="compEmailBusca" class="block text-xs font-medium text-slate-400 mb-1.5">E-mail cadastrado *</label>
            <input
              id="compEmailBusca"
              type="email"
              autocomplete="email"
              autocapitalize="none"
              spellcheck="false"
              placeholder="cliente@email.com"
              oninput="document.getElementById('compErroEmail').textContent = '';"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); verificarEmailComprovante(); }"
              class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
            />
          </div>

          <div id="compErroEmail" class="text-sm text-rose-400 font-medium"></div>

          <button
            id="btnCompVerificarEmail"
            type="button"
            onclick="verificarEmailComprovante()"
            class="w-full py-4 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer"
          >
            Verificar e continuar →
          </button>

          <button
            type="button"
            onclick="irCadastroComprovante()"
            class="w-full py-3.5 px-4 rounded-xl border border-slate-700 hover:border-indigo-400 text-slate-200 font-semibold text-sm transition cursor-pointer"
          >
            📝 Não tenho cadastro — Cadastrar agora
          </button>
        </div>

        <!-- Passo 02: Dados do pagamento, anexo e envio -->
        <div id="compPassoEnvio" class="hidden space-y-5">
          <div>
            <span class="inline-block bg-teal-500/20 text-teal-300 border border-teal-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-2">
              Enviar Comprovante — Passo 02
            </span>
            <h2 class="text-xl font-extrabold text-slate-50">📤 Envie seu comprovante</h2>
          </div>

          <div id="compDadosCliente"></div>

          <!-- 01. Dados do pagamento -->
          <div class="space-y-4">
            <h3 class="text-sm font-bold text-sky-400">01. Dados do pagamento</h3>

            <div id="compSelectContratoWrap" class="hidden space-y-1.5">
              <label for="compSelectContrato" class="block text-xs font-medium text-slate-400">
                Contrato ou parcela referente ao pagamento
              </label>
              <select
                id="compSelectContrato"
                onchange="aoTrocarParcelaComprovante()"
                class="w-full px-3.5 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              ></select>
              <p id="compInfoParcelaSel" class="text-xs text-sky-300 leading-relaxed"></p>
            </div>

            <div>
              <label for="compValorPago" class="block text-xs font-medium text-slate-400 mb-1.5">Valor pago (R$) *</label>
              <input
                id="compValorPago"
                type="text"
                inputmode="numeric"
                placeholder="R$ 0,00"
                oninput="mascaraMoeda(this); aoAlterarDadosComprovante();"
                class="w-full px-4 py-3.5 rounded-xl border border-slate-700 bg-slate-950 text-emerald-400 text-xl font-extrabold tracking-wide focus:outline-none focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20"
              />
            </div>
          </div>

          <!-- 02. Anexo do comprovante -->
          <div id="compBlocoArquivo" class="mt-6 pt-5 border-t border-slate-800 space-y-3">
            <h3 class="text-sm font-bold text-sky-400">02. Anexe o comprovante</h3>

            <input
              id="compInputArquivo"
              type="file"
              accept="image/*,application/pdf"
              onchange="processarArquivoComprovante(this)"
              class="hidden"
            />

            <label
              id="compAreaUpload"
              for="compInputArquivo"
              class="w-full border-2 border-dashed border-slate-700 hover:border-teal-400 bg-slate-900/40 hover:bg-slate-900/70 rounded-2xl p-6 flex flex-col items-center justify-center text-center transition cursor-pointer"
            >
              <span class="text-4xl mb-2">📸</span>
              <strong class="text-sm sm:text-base text-slate-100">
                Toque para escolher a foto ou comprovante
              </strong>
              <span class="text-xs text-slate-400 mt-1 leading-relaxed">
                Aceita imagem (JPG, PNG, WEBP) ou arquivo PDF.
              </span>
            </label>

            <div id="compPdfStatus" class="hidden rounded-2xl border border-emerald-500/40 bg-emerald-950/25 p-4 space-y-3">
              <div class="flex items-start justify-between gap-3">
                <div class="min-w-0 space-y-0.5">
                  <strong id="compPdfBadge" class="block text-sm text-emerald-300"></strong>
                  <span id="compNomePdf" class="block text-xs text-slate-200 font-mono break-all"></span>
                  <span id="compResumoTamanhos" class="block text-[11px] text-slate-400"></span>
                </div>
                <button
                  type="button"
                  onclick="resetarArquivoComprovante()"
                  class="px-2.5 py-1 rounded-lg border border-rose-500/40 hover:border-rose-400 text-rose-300 text-xs font-semibold shrink-0 cursor-pointer transition"
                >
                  Remover
                </button>
              </div>

              <div id="compPreviewWrap" class="hidden flex-col items-center gap-2 pt-3 border-t border-emerald-500/25">
                <span class="text-[11px] font-semibold text-slate-300">Prévia da imagem anexada</span>
                <img
                  id="compPreviewImg"
                  src=""
                  alt="Prévia do comprovante"
                  class="max-h-56 w-auto rounded-xl border border-slate-700 object-contain bg-white"
                />
              </div>
            </div>
          </div>

          <!-- 03. Envio final -->
          <div id="compBlocoEnvio" class="mt-6 pt-5 border-t border-slate-800 space-y-3 pb-4">
            <h3 class="text-sm font-bold text-sky-400">03. Enviar comprovante</h3>

            <div id="compErroEnvio" class="text-sm text-rose-400 font-medium"></div>

            <button
              id="btnCompEnviarPdf"
              type="button"
              onclick="enviarComprovantePdf()"
              class="w-full py-4 px-4 rounded-xl bg-teal-600 hover:bg-teal-500 active:scale-[0.99] disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm sm:text-base transition cursor-pointer flex items-center justify-center gap-2"
            >
              <span>Enviar Comprovante</span>
            </button>

            <div id="compSucessoEnvio" class="hidden rounded-xl border border-emerald-500/50 bg-emerald-950/30 p-4 text-sm text-emerald-200 leading-relaxed space-y-3">
              <div class="space-y-1">
                <strong id="compSucessoTitulo" class="block text-emerald-300">✅ Comprovante enviado com sucesso!</strong>
                <p id="compSucessoTexto" class="text-xs text-slate-200 leading-relaxed"></p>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-1">
                <button
                  type="button"
                  onclick="resetarArquivoComprovante()"
                  class="w-full py-2.5 px-3 rounded-xl border border-emerald-500/40 bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-200 font-bold text-xs transition cursor-pointer"
                >
                  📎 Enviar outro comprovante
                </button>
                <button
                  type="button"
                  onclick="voltarMenu()"
                  class="w-full py-2.5 px-3 rounded-xl border border-slate-600 hover:border-slate-400 text-slate-200 font-semibold text-xs transition cursor-pointer"
                >
                  🏠 Voltar ao Início
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

    </div>
  </main>

  <!-- ================= BARRA VERDE FIXA INFERIOR ================= -->
  <nav class="tema-nav-inferior fixed bottom-0 inset-x-0 z-30 bg-slate-950/90 backdrop-blur border-t border-slate-800/80 px-4 py-3">
    <div class="w-full max-w-3xl mx-auto">
      <div class="tema-barra-primaria w-full bg-emerald-600 rounded-2xl shadow-lg shadow-emerald-950/60 overflow-hidden flex items-stretch divide-x divide-emerald-400/40">
        <button
          id="btnBarraVoltar"
          type="button"
          onclick="voltar()"
          class="hidden flex-1 py-3.5 px-3 sm:px-4 bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-bold text-xs sm:text-base transition cursor-pointer items-center justify-center gap-1.5"
        >
          <span>←</span>
          <span>Voltar</span>
        </button>

        <button
          id="btnBarraPix"
          type="button"
          onclick="abrirPixEmpresaFixo()"
          class="flex flex-1 py-3.5 px-3 sm:px-4 bg-emerald-600 hover:bg-emerald-500 active:bg-emerald-700 text-white font-bold text-xs sm:text-base transition cursor-pointer items-center justify-center gap-2"
        >
          <span>📲</span>
          <span>Ver QR Code e chave Pix</span>
        </button>
      </div>
    </div>
  </nav>

  <!-- ================= NOTIFICAÇÃO DISCRETA (TOAST) ================= -->
  <div
    id="toastNotificacao"
    class="hidden fixed bottom-24 left-1/2 -translate-x-1/2 z-[60] w-[92%] max-w-md px-4 py-3 rounded-xl border text-sm font-semibold text-center shadow-2xl transition-all duration-200"
  ></div>

  <!-- ================= MODAL OCULTO: ACESSO COM SENHA (PAINEL ADMIN) ================= -->
  <div
    id="modalAdminAuth"
    onclick="if(event.target===this) fecharModalAdminAuth();"
    class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm items-center justify-center p-4"
  >
    <div class="tema-modal-card w-full max-w-sm rounded-2xl border border-slate-700 bg-slate-900 p-5 space-y-4 shadow-2xl">
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="inline-block bg-amber-500/20 text-amber-300 border border-amber-500/30 text-[10px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full">
            Área restrita
          </span>
          <h2 id="adminAuthTitulo" class="text-lg font-extrabold text-slate-50 mt-1.5">Acesso do administrador</h2>
          <p id="adminAuthSubtitulo" class="text-xs text-slate-400 mt-0.5 leading-relaxed">
            Digite a senha salva na nuvem para abrir o painel de perfil, cores e configurações.
          </p>
        </div>
        <button
          type="button"
          onclick="fecharModalAdminAuth()"
          class="w-8 h-8 rounded-lg border border-slate-700 text-slate-300 hover:border-rose-400 hover:text-rose-300 flex items-center justify-center cursor-pointer shrink-0"
        >
          ✕
        </button>
      </div>

      <div class="space-y-3">
        <div>
          <label for="adminAuthSenha" class="block text-xs font-medium text-slate-400 mb-1">Senha *</label>
          <div class="flex gap-2">
            <input
              id="adminAuthSenha"
              type="password"
              autocomplete="current-password"
              placeholder="Digite a senha"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); confirmarSenhaAdmin(); }"
              class="flex-1 px-3.5 py-3 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500"
            />
            <button
              type="button"
              onclick="alternarVisibilidadeSenhaAdmin('adminAuthSenha', this)"
              class="px-3 rounded-xl border border-slate-700 text-xs text-slate-300 hover:border-sky-400 cursor-pointer"
            >
              👁️
            </button>
          </div>
        </div>

        <div id="adminAuthConfirmWrap" class="hidden">
          <label for="adminAuthSenhaConfirm" class="block text-xs font-medium text-slate-400 mb-1">Confirmar nova senha *</label>
          <input
            id="adminAuthSenhaConfirm"
            type="password"
            autocomplete="new-password"
            placeholder="Repita a senha"
            onkeydown="if(event.key==='Enter'){ event.preventDefault(); confirmarSenhaAdmin(); }"
            class="w-full px-3.5 py-3 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm focus:outline-none focus:border-sky-500"
          />
        </div>

        <div id="adminAuthErro" class="text-xs font-semibold text-rose-400 leading-relaxed"></div>
      </div>

      <div class="flex gap-2 pt-1">
        <button
          type="button"
          onclick="fecharModalAdminAuth()"
          class="flex-1 py-3 rounded-xl border border-slate-700 text-slate-200 font-semibold text-sm cursor-pointer"
        >
          Cancelar
        </button>
        <button
          id="btnAdminAuthConfirmar"
          type="button"
          onclick="confirmarSenhaAdmin()"
          class="flex-1 py-3 rounded-xl bg-sky-600 hover:bg-sky-500 disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm cursor-pointer"
        >
          Entrar
        </button>
      </div>
    </div>
  </div>

  <!-- ================= MODAL OCULTO: PAINEL ADMIN (PERFIL/WHATSAPP, CORES, EMPRESA, PARCELAS, SENHA) ================= -->
  <div
    id="modalAdminPainel"
    onclick="if(event.target===this) fecharModalAdminPainel();"
    class="hidden fixed inset-0 z-50 bg-slate-950/85 backdrop-blur-sm items-center justify-center p-2 sm:p-4"
  >
    <div class="tema-modal-card w-full max-w-2xl max-h-[92vh] rounded-2xl border border-slate-700 bg-slate-900 flex flex-col shadow-2xl overflow-hidden">
      <!-- Topo -->
      <div class="px-4 sm:px-5 py-3.5 border-b border-slate-800 flex items-center justify-between gap-3 shrink-0">
        <div class="min-w-0">
          <h2 class="text-base sm:text-lg font-extrabold text-slate-50">🎛️ Painel do Administrador</h2>
          <p class="text-[11px] text-slate-400">Alterações salvas direto na nuvem para todos os clientes.</p>
        </div>
        <button
          type="button"
          onclick="fecharModalAdminPainel()"
          class="px-3 py-1.5 rounded-lg border border-slate-700 text-xs font-semibold text-slate-200 hover:border-rose-400 hover:text-rose-300 cursor-pointer shrink-0"
        >
          Fechar ✕
        </button>
      </div>

      <!-- Abas -->
      <div class="grid grid-cols-5 gap-1 p-2 border-b border-slate-800 shrink-0 text-[10px] sm:text-xs font-bold">
        <button id="abaBtnPerfil" type="button" onclick="trocarAbaAdmin('PERFIL')" class="py-2 px-1 rounded-xl bg-sky-600 text-white cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"><span>👤</span><span>Perfil</span></button>
        <button id="abaBtnCores" type="button" onclick="trocarAbaAdmin('CORES')" class="py-2 px-1 rounded-xl border border-slate-700 text-slate-300 cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"><span>🎨</span><span>Cores</span></button>
        <button id="abaBtnEmpresa" type="button" onclick="trocarAbaAdmin('EMPRESA')" class="py-2 px-1 rounded-xl border border-slate-700 text-slate-300 cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"><span>⚙️</span><span>Empresa</span></button>
        <button id="abaBtnParcelas" type="button" onclick="trocarAbaAdmin('PARCELAS')" class="py-2 px-1 rounded-xl border border-slate-700 text-slate-300 cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"><span>✅</span><span>Parcelas</span></button>
        <button id="abaBtnSenha" type="button" onclick="trocarAbaAdmin('SENHA')" class="py-2 px-1 rounded-xl border border-slate-700 text-slate-300 cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"><span>🔒</span><span>Senha</span></button>
      </div>

      <!-- Corpo com rolagem -->
      <div class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-5">

        <!-- ABA 01: PERFIL E TROCA DO WHATSAPP -->
        <div id="adminAbaPerfil" class="space-y-4">
          <div class="rounded-2xl border border-slate-700 bg-slate-950/40 p-4 flex items-center gap-3.5">
            <div class="tema-foto-borda w-14 h-14 rounded-full overflow-hidden border-2 border-yellow-400/90 bg-sky-950 flex items-center justify-center shrink-0 shadow-md">
              <img
                id="imgPerfilAdmin"
                src=""
                alt="marcondes mão na obra"
                referrerpolicy="no-referrer"
                onerror="this.classList.add('hidden'); var fb = document.getElementById('fallbackPerfilAdmin'); if (fb) fb.classList.remove('hidden');"
                class="w-full h-full object-cover"
              />
              <span id="fallbackPerfilAdmin" class="hidden text-xs font-extrabold tracking-tight text-yellow-300">MMO</span>
            </div>

            <div class="min-w-0 flex-1 space-y-1">
              <strong class="block text-sm sm:text-base font-extrabold text-slate-50 truncate lowercase">marcondes mão na obra</strong>
              <div class="flex flex-wrap items-center gap-2">
                <span id="perfilWhatsappBadge" class="inline-block px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-600/25 border border-emerald-500/40 text-emerald-300">Ativo</span>
                <span id="perfilWhatsappAtualTexto" class="text-xs font-semibold text-slate-200"></span>
              </div>
              <a
                id="perfilLinkTestarAtual"
                href="#"
                target="_blank"
                rel="noopener noreferrer"
                class="hidden text-[11px] font-semibold text-sky-300 hover:underline"
              >
                Abrir WhatsApp atual ↗
              </a>
            </div>
          </div>

          <div class="rounded-2xl border border-slate-700 bg-slate-950/40 p-4 space-y-3.5">
            <div>
              <strong class="block text-xs uppercase tracking-wider text-sky-400">Número do WhatsApp</strong>
              <p class="text-[11px] text-slate-400 mt-0.5 leading-relaxed">
                Troque o número usado no botão de WhatsApp que continua no mesmo lugar da tela inicial. As alterações valem imediatamente para todos os clientes.
              </p>
            </div>

            <label class="flex items-center gap-2.5 text-xs text-slate-200 cursor-pointer">
              <input
                id="cfgPerfilWhatsappAtivo"
                type="checkbox"
                checked
                onchange="aoAlternarWhatsappAtivoPerfil()"
                class="w-4 h-4 accent-emerald-500 shrink-0"
              />
              <span>Exibir botão do WhatsApp na tela inicial</span>
            </label>

            <div>
              <div class="flex items-center justify-between gap-2 mb-1">
                <label for="cfgPerfilWhatsapp" class="block text-xs font-medium text-slate-300">WhatsApp com código de área (10 ou 11 números)</label>
                <button
                  id="btnLimparWhatsappPerfil"
                  type="button"
                  onclick="limparWhatsappPerfil()"
                  class="py-0.5 px-2 rounded-lg border border-slate-600 hover:border-rose-400 text-[11px] font-semibold text-slate-300 hover:text-rose-300 cursor-pointer transition"
                >
                  Limpar
                </button>
              </div>
              <input
                id="cfgPerfilWhatsapp"
                type="tel"
                inputmode="numeric"
                maxlength="19"
                placeholder="(00) 00000-0000"
                oninput="aoDigitarWhatsappPerfil(this)"
                onkeydown="if(event.key==='Enter'){ event.preventDefault(); salvarWhatsappPerfilAdmin(); }"
                class="w-full px-3.5 py-3 rounded-xl border border-slate-700 bg-slate-950 text-emerald-400 text-base font-bold tracking-wide focus:outline-none focus:border-sky-500 disabled:opacity-50 disabled:cursor-not-allowed"
              />
            </div>

            <div id="perfilPreviaWhatsappBox" class="rounded-xl border border-slate-700 bg-slate-900/50 p-3 text-xs space-y-1.5">
              <span id="perfilPreviaWhatsappTexto" class="block text-slate-300 leading-relaxed"></span>
              <a
                id="perfilPreviaWhatsappLink"
                href="#"
                target="_blank"
                rel="noopener noreferrer"
                class="hidden inline-flex items-center gap-1 font-bold text-emerald-300 hover:underline"
              >
                <span>Testar número no WhatsApp</span>
                <span>↗</span>
              </a>
            </div>
          </div>

          <div id="adminMsgPerfil" class="text-xs font-semibold"></div>

          <button
            id="btnSalvarWhatsappPerfil"
            type="button"
            onclick="salvarWhatsappPerfilAdmin()"
            class="w-full py-3.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm cursor-pointer transition"
          >
            💾 Salvar WhatsApp na nuvem
          </button>
        </div>

        <!-- ABA 02: CORES E TEMAS -->
        <div id="adminAbaCores" class="hidden space-y-4">
          <div>
            <strong class="block text-xs uppercase tracking-wider text-sky-400 mb-2">Temas prontos (01 toque)</strong>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
              <button type="button" onclick="aplicarTemaProntoAdmin('PADRAO')" class="p-2.5 rounded-xl border border-slate-700 hover:border-sky-400 bg-slate-950/40 text-left transition cursor-pointer">
                <div class="flex gap-1 mb-1.5">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#020617] border border-slate-600"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#059669]"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#0284c7]"></span>
                </div>
                <strong class="block text-[11px] text-slate-100">Padrão Escuro</strong>
              </button>

              <button type="button" onclick="aplicarTemaProntoAdmin('DOURADO')" class="p-2.5 rounded-xl border border-slate-700 hover:border-yellow-400 bg-slate-950/40 text-left transition cursor-pointer">
                <div class="flex gap-1 mb-1.5">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#09090b] border border-slate-600"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#ca8a04]"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#eab308]"></span>
                </div>
                <strong class="block text-[11px] text-slate-100">Preto &amp; Dourado</strong>
              </button>

              <button type="button" onclick="aplicarTemaProntoAdmin('CORPORATIVO')" class="p-2.5 rounded-xl border border-slate-700 hover:border-sky-400 bg-slate-950/40 text-left transition cursor-pointer">
                <div class="flex gap-1 mb-1.5">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#0b1120] border border-slate-600"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#0ea5e9]"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#38bdf8]"></span>
                </div>
                <strong class="block text-[11px] text-slate-100">Azul Profissional</strong>
              </button>

              <button type="button" onclick="aplicarTemaProntoAdmin('CLARO')" class="p-2.5 rounded-xl border border-slate-700 hover:border-emerald-400 bg-slate-950/40 text-left transition cursor-pointer">
                <div class="flex gap-1 mb-1.5">
                  <span class="w-3.5 h-3.5 rounded-full bg-[#f1f5f9] border border-slate-400"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#059669]"></span>
                  <span class="w-3.5 h-3.5 rounded-full bg-[#0284c7]"></span>
                </div>
                <strong class="block text-[11px] text-slate-100">Claro Limpo</strong>
              </button>
            </div>
          </div>

          <div class="rounded-2xl border border-slate-700 bg-slate-950/40 p-4 space-y-3 text-xs">
            <strong class="block text-xs uppercase tracking-wider text-sky-400">Personalização manual</strong>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-800 bg-slate-900/40">
                <div class="min-w-0">
                  <label for="cfgCorFundo" class="block font-semibold text-slate-200">Cor de fundo</label>
                  <span id="cfgCorFundoHex" class="text-[11px] font-mono text-slate-400">#020617</span>
                </div>
                <input id="cfgCorFundo" type="color" value="#020617" oninput="aoMudarCorAdmin()" class="w-11 h-9 shrink-0" />
              </div>

              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-800 bg-slate-900/40">
                <div class="min-w-0">
                  <label for="cfgCorCabecalho" class="block font-semibold text-slate-200">Cor do cabeçalho</label>
                  <span id="cfgCorCabecalhoHex" class="text-[11px] font-mono text-slate-400">#0f172a</span>
                </div>
                <input id="cfgCorCabecalho" type="color" value="#0f172a" oninput="aoMudarCorAdmin()" class="w-11 h-9 shrink-0" />
              </div>

              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-800 bg-slate-900/40">
                <div class="min-w-0">
                  <label for="cfgCorPrimaria" class="block font-semibold text-slate-200">Cor principal</label>
                  <span id="cfgCorPrimariaHex" class="text-[11px] font-mono text-slate-400">#059669</span>
                </div>
                <input id="cfgCorPrimaria" type="color" value="#059669" oninput="aoMudarCorAdmin()" class="w-11 h-9 shrink-0" />
              </div>

              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-800 bg-slate-900/40">
                <div class="min-w-0">
                  <label for="cfgCorDestaque" class="block font-semibold text-slate-200">Cor de destaque</label>
                  <span id="cfgCorDestaqueHex" class="text-[11px] font-mono text-slate-400">#0284c7</span>
                </div>
                <input id="cfgCorDestaque" type="color" value="#0284c7" oninput="aoMudarCorAdmin()" class="w-11 h-9 shrink-0" />
              </div>

              <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border border-slate-800 bg-slate-900/40 sm:col-span-2">
                <div class="min-w-0">
                  <label for="cfgCorBordaFoto" class="block font-semibold text-slate-200">Cor da borda da foto</label>
                  <span id="cfgCorBordaFotoHex" class="text-[11px] font-mono text-slate-400">#facc15</span>
                </div>
                <input id="cfgCorBordaFoto" type="color" value="#facc15" oninput="aoMudarCorAdmin()" class="w-11 h-9 shrink-0" />
              </div>
            </div>

            <div class="space-y-2 pt-2 border-t border-slate-800">
              <label class="flex items-center gap-2.5 text-xs text-slate-200 cursor-pointer">
                <input id="cfgTemaClaro" type="checkbox" onchange="aoMudarCorAdmin()" class="w-4 h-4 accent-sky-500 shrink-0" />
                <span>Ativar modo claro com alto contraste</span>
              </label>

              <label class="flex items-center gap-2.5 text-xs text-slate-200 cursor-pointer">
                <input id="cfgSincronizarPdf" type="checkbox" checked onchange="aoMudarCorAdmin()" class="w-4 h-4 accent-emerald-500 shrink-0" />
                <span>Aplicar cores de destaque também no contrato em PDF</span>
              </label>
            </div>
          </div>

          <div id="adminMsgCores" class="text-xs font-semibold"></div>

          <div class="flex flex-col sm:flex-row gap-2">
            <button
              id="btnSalvarTemaAdmin"
              type="button"
              onclick="salvarTemaAdmin()"
              class="flex-1 py-3.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm cursor-pointer transition"
            >
              💾 Salvar cores na nuvem
            </button>
            <button
              type="button"
              onclick="restaurarTemaPadraoAdmin()"
              class="py-3.5 px-4 rounded-xl border border-slate-700 hover:border-amber-400 text-slate-200 font-semibold text-sm cursor-pointer transition"
            >
              Restaurar padrão
            </button>
          </div>
        </div>

        <!-- ABA 03: CONFIGURAÇÕES DA EMPRESA -->
        <div id="adminAbaEmpresa" class="hidden space-y-4">
          <div class="space-y-3 text-xs">
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label for="cfgJurosPercentual" class="block font-medium text-slate-300 mb-1">Juros parcelamento (%)</label>
                <input id="cfgJurosPercentual" type="number" min="0" max="500" step="1" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
              </div>
              <div>
                <label for="cfgMaxParcelas" class="block font-medium text-slate-300 mb-1">Máximo de parcelas (02 a 12)</label>
                <input id="cfgMaxParcelas" type="number" min="2" max="12" step="1" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
              </div>
            </div>

            <div>
              <label for="cfgChavePix" class="block font-medium text-slate-300 mb-1">Chave Pix oficial (Telefone, e-mail, CPF/CNPJ ou aleatória)</label>
              <input id="cfgChavePix" type="text" placeholder="12991301885" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
            </div>

            <div class="rounded-xl border border-slate-700 bg-slate-950/40 p-3 flex items-center justify-between gap-3">
              <div class="min-w-0">
                <span class="block font-medium text-slate-300">WhatsApp da empresa</span>
                <strong id="empresaWhatsappResumo" class="block text-sm text-emerald-400 truncate mt-0.5"></strong>
              </div>
              <button
                type="button"
                onclick="trocarAbaAdmin('PERFIL')"
                class="py-2 px-3 rounded-lg border border-sky-500/50 hover:border-sky-400 text-sky-300 text-xs font-bold shrink-0 cursor-pointer transition"
              >
                Alterar no Perfil →
              </button>
            </div>
          </div>

          <div id="adminMsgEmpresa" class="text-xs font-semibold"></div>

          <button
            id="btnSalvarEmpresaAdmin"
            type="button"
            onclick="salvarConfigEmpresaAdmin()"
            class="w-full py-3.5 px-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm cursor-pointer transition"
          >
            💾 Salvar configurações na nuvem
          </button>
        </div>

        <!-- ABA 04: BAIXA DE PARCELAS (MARCAR COMO PAGA / REABRIR) -->
        <div id="adminAbaParcelas" class="hidden space-y-4">
          <div class="flex gap-2">
            <input
              id="adminBuscaClienteInput"
              type="text"
              placeholder="E-mail ou ID do cliente (ex.: F2356)"
              onkeydown="if(event.key==='Enter'){ event.preventDefault(); buscarClienteAdminParcelas(); }"
              class="flex-1 px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm"
            />
            <button
              id="btnAdminBuscarCliente"
              type="button"
              onclick="buscarClienteAdminParcelas()"
              class="px-4 py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white font-bold text-xs sm:text-sm cursor-pointer shrink-0"
            >
              Buscar
            </button>
          </div>
          <div id="adminResultadoParcelas" class="space-y-3 text-xs sm:text-sm text-slate-300">
            <p class="text-xs text-slate-400">Digite o e-mail ou o ID único do cliente (ex.: <strong>F2356</strong>) para visualizar contratos e dar baixa nas parcelas pagas.</p>
          </div>
        </div>

        <!-- ABA 05: TROCAR SENHA -->
        <div id="adminAbaSenha" class="hidden space-y-4">
          <div class="space-y-3 text-xs">
            <div>
              <label for="adminSenhaAtual" class="block font-medium text-slate-300 mb-1">Senha atual *</label>
              <input id="adminSenhaAtual" type="password" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
            </div>
            <div>
              <label for="adminSenhaNova" class="block font-medium text-slate-300 mb-1">Nova senha * (mínimo 06 caracteres)</label>
              <input id="adminSenhaNova" type="password" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
            </div>
            <div>
              <label for="adminSenhaNovaConf" class="block font-medium text-slate-300 mb-1">Confirmar nova senha *</label>
              <input id="adminSenhaNovaConf" type="password" class="w-full px-3 py-2.5 rounded-xl border border-slate-700 bg-slate-950 text-slate-100 text-sm" />
            </div>
          </div>

          <div id="adminMsgSenha" class="text-xs font-semibold"></div>

          <button
            id="btnAlterarSenhaAdmin"
            type="button"
            onclick="alterarSenhaAdmin()"
            class="w-full py-3.5 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 disabled:bg-slate-700 disabled:cursor-not-allowed text-white font-bold text-sm cursor-pointer transition"
          >
            🔒 Atualizar senha na nuvem
          </button>

          <p class="text-[11px] text-slate-400 leading-relaxed border-t border-slate-800 pt-3">
            A senha é salva na nuvem exclusivamente como código criptográfico (hash SHA-256 com salt aleatório), nunca em texto puro. Para segurança máxima no servidor contra alterações externas, recomenda-se configurar as regras do Firebase Realtime Database junto com Firebase Authentication.
          </p>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= SCRIPT PRINCIPAL ================= -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getDatabase, ref, set, get, remove } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

    // ================= CONFIGURAÇÃO DO FIREBASE =================
    const firebaseConfig = {
      apiKey: "AIzaSyCQpbhz5fkbtBpfwyTd87S58Ok-fIszdxY",
      authDomain: "suporte-de-pagamentos.firebaseapp.com",
      databaseURL: "https://suporte-de-pagamentos-default-rtdb.firebaseio.com",
      projectId: "suporte-de-pagamentos",
      storageBucket: "suporte-de-pagamentos.firebasestorage.app",
      messagingSenderId: "292484581004",
      appId: "1:292484581004:web:25bda5624597fe8096dda9",
      measurementId: "G-FH83MZVEBD"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    const RAIZ = "aplicativo_parcelamento/clientes";
    const PRE_CADASTROS = "aplicativo_parcelamento/pre_cadastros";
    const EMAILS_INDEX = "aplicativo_parcelamento/emails";
    const INDICE_EMAIL = "aplicativo_parcelamento/por_email";
    const IDS_CLIENTES = "aplicativo_parcelamento/ids_clientes";
    const CONFIG_SISTEMA = "aplicativo_parcelamento/config_sistema";

    const CACHE_TEMA_KEY = "mmo_tema_cache_v1";
    const CACHE_CONFIG_KEY = "mmo_config_cache_v1";
    const ADMIN_LOCK_KEY = "mmo_admin_lock_v1";

    // Temas prontos para troca em 01 toque no painel oculto
    const TEMAS_PRONTOS = {
      PADRAO: {
        nome: "Padrão Escuro",
        corFundo: "#020617",
        corCabecalho: "#0f172a",
        corPrimaria: "#059669",
        corDestaque: "#0284c7",
        corBordaFoto: "#facc15",
        claro: false,
        sincronizarPdf: true
      },
      DOURADO: {
        nome: "Preto & Dourado",
        corFundo: "#09090b",
        corCabecalho: "#18181b",
        corPrimaria: "#ca8a04",
        corDestaque: "#eab308",
        corBordaFoto: "#fde047",
        claro: false,
        sincronizarPdf: true
      },
      CORPORATIVO: {
        nome: "Azul Profissional",
        corFundo: "#0b1120",
        corCabecalho: "#111c33",
        corPrimaria: "#0ea5e9",
        corDestaque: "#38bdf8",
        corBordaFoto: "#fbbf24",
        claro: false,
        sincronizarPdf: true
      },
      CLARO: {
        nome: "Claro Limpo",
        corFundo: "#f1f5f9",
        corCabecalho: "#ffffff",
        corPrimaria: "#059669",
        corDestaque: "#0284c7",
        corBordaFoto: "#eab308",
        claro: true,
        sincronizarPdf: true
      }
    };

    const CONFIG_EMPRESA_PADRAO = {
      jurosPercentual: 100,
      maxParcelas: 6,
      chavePixExibicao: "12991301885",
      whatsapp: "12991301885"
    };

    let temaAtualConfig = { ...TEMAS_PRONTOS.PADRAO };
    let temaSalvoNuvem = { ...TEMAS_PRONTOS.PADRAO };
    let configEmpresaAtual = { ...CONFIG_EMPRESA_PADRAO };

    // ================= DADOS INSTITUCIONAIS E CHAVE PIX FIXA =================
    const EMPRESA_INFO = {
      nomeExibicao: "marcondes mão na obra",
      subtitulo: "suporte de pagamentos",
      ramo: "CONSTRUÇÃO - REFORMA - MANUTENÇÃO E SERVIÇOS GERAIS",
      responsavel: "MARCONDES (MARCONDES MÃO NA OBRA)",
      cnpj: "15.602.645/0001-71",
      logradouro: "Avenida Marechal Deodoro",
      numero: "351",
      bairro: "Centro",
      cidade: "Taubaté",
      estado: "São Paulo",
      cep: "12080-000",
      endereco: "Logradouro: Avenida Marechal Deodoro - Número: 351 - Bairro: Centro - Cidade: Taubaté - Estado: São Paulo - Código de Endereçamento Postal (CEP): 12080-000",
      foro: "Comarca de Taubaté, Estado de São Paulo",
      cidadeEstado: "Cidade: Taubaté - Estado: São Paulo"
    };

    const ESTADOS_BRASIL = {
      AC: "Acre",
      AL: "Alagoas",
      AP: "Amapá",
      AM: "Amazonas",
      BA: "Bahia",
      CE: "Ceará",
      DF: "Distrito Federal",
      ES: "Espírito Santo",
      GO: "Goiás",
      MA: "Maranhão",
      MT: "Mato Grosso",
      MS: "Mato Grosso do Sul",
      MG: "Minas Gerais",
      PA: "Pará",
      PB: "Paraíba",
      PR: "Paraná",
      PE: "Pernambuco",
      PI: "Piauí",
      RJ: "Rio de Janeiro",
      RN: "Rio Grande do Norte",
      RS: "Rio Grande do Sul",
      RO: "Rondônia",
      RR: "Roraima",
      SC: "Santa Catarina",
      SP: "São Paulo",
      SE: "Sergipe",
      TO: "Tocantins"
    };

    const PIX_EMPRESA = {
      chaveExibicao: "12991301885",
      chaveBrCode: "+5512991301885",
      nomeRecebedor: "MARCONDES MAO NA OBRA",
      cidadeRecebedor: "TAUBATE"
    };

    // ================= CONFIGURAÇÃO DOS 07 TIPOS DE LOCAL (SOMENTE CAMPOS OBRIGATÓRIOS) =================
    const TIPOS_ENDERECO = {
      CASA: {
        rotulo: "Casa",
        icone: "🏠",
        btnId: "btnTipoCasa",
        ehApartamento: false,
        tituloPasso4: "🏠 Dados da casa",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número.",
        labelNumero: "Número da casa *",
        placeholderNumero: "Exemplo: 05, 123 ou Sem número"
      },
      APARTAMENTO: {
        rotulo: "Apartamento",
        icone: "🏢",
        btnId: "btnTipoApartamento",
        ehApartamento: true,
        tituloPasso4: "🏢 Dados do apartamento",
        subtituloPasso4: "Preencha separadamente o condomínio, número, torre e apartamento."
      },
      LANCHONETE: {
        rotulo: "Lanchonete",
        icone: "🍔",
        btnId: "btnTipoLanchonete",
        ehApartamento: false,
        tituloPasso4: "🍔 Dados da lanchonete",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número.",
        labelNumero: "Número *",
        placeholderNumero: "Exemplo: 05, 250 ou Sem número"
      },
      RESTAURANTE: {
        rotulo: "Restaurante",
        icone: "🍽️",
        btnId: "btnTipoRestaurante",
        ehApartamento: false,
        tituloPasso4: "🍽️ Dados do restaurante",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número.",
        labelNumero: "Número *",
        placeholderNumero: "Exemplo: 08, 410 ou Sem número"
      },
      LOJA: {
        rotulo: "Loja / Comércio",
        icone: "🏪",
        btnId: "btnTipoLoja",
        ehApartamento: false,
        tituloPasso4: "🏪 Dados da loja / comércio",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número.",
        labelNumero: "Número *",
        placeholderNumero: "Exemplo: 04, 180 ou Sem número"
      },
      EMPRESA: {
        rotulo: "Empresa / Sala",
        icone: "🏛️",
        btnId: "btnTipoEmpresa",
        ehApartamento: false,
        tituloPasso4: "🏛️ Dados da empresa / sala",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número.",
        labelNumero: "Número *",
        placeholderNumero: "Exemplo: 351 ou Sem número"
      },
      OBRA: {
        rotulo: "Obra / Terreno",
        icone: "🏗️",
        btnId: "btnTipoObra",
        ehApartamento: false,
        tituloPasso4: "🏗️ Dados da obra / terreno",
        subtituloPasso4: "Confira os dados bloqueados do Código de Endereçamento Postal (CEP) e informe o número ou toque em 'Sem número'.",
        labelNumero: "Número *",
        placeholderNumero: "Exemplo: 09, 90 ou Sem número"
      }
    };

    // ================= INTEGRAÇÃO COM A PLANILHA (GOOGLE APPS SCRIPT) =================
    const URL_PLANILHA_COMPROVANTE = "https://script.google.com/macros/s/AKfycbz0tsHSDqnFdntXRR1s2eElu1YU9yf3fkUGWlvaPKUHfbUx-dKb2vhM6kzoVJtjMajm/exec";
    const LIMITE_MAX_BASE64_CHARS = 22000000;
    const LIMITE_MAX_PDF_RAW_BYTES = Math.floor(LIMITE_MAX_BASE64_CHARS * 0.72);

    // Alternativas para carregar a foto de perfil do Google Drive
    const DRIVE_ID_FOTO = "1Ud1ZYFVx4IPOOvrApPGtq0IUvCE3H4IB";
    const FONTES_FOTO_PERFIL = [
      `https://drive.google.com/thumbnail?id=${DRIVE_ID_FOTO}&sz=w300`,
      `https://lh3.googleusercontent.com/d/${DRIVE_ID_FOTO}=w300`,
      `https://drive.google.com/uc?export=view&id=${DRIVE_ID_FOTO}`
    ];
    const FONTES_FOTO_PDF = [
      `https://lh3.googleusercontent.com/d/${DRIVE_ID_FOTO}=w400`,
      `https://drive.google.com/thumbnail?id=${DRIVE_ID_FOTO}&sz=w400`,
      `https://drive.google.com/uc?export=view&id=${DRIVE_ID_FOTO}`
    ];
    let indiceFonteFoto = 0;
    let fotoPerfilPdfCache = null;
    let fotoPerfilPdfPromise = null;

    // ================= ESTADO GLOBAL DO APLICATIVO =================
    let telaAtual = "telaMenu";
    let passoCadastroAtual = 1;
    let passoPagAtual = 1;
    let passoContratoAtual = "BUSCA";
    let passoCompAtual = 1;

    let cadTipoEndereco = "";
    let cadDadosCep = null;
    let buscandoCep = false;
    let ultimoCepAutoBuscado = "";
    let timerAutoBuscaCep = null;
    let timerAutoAvancoCep = null;

    let modoPagamento = "AVISTA";
    let origemCadastro = "MENU";
    let origemComprovante = "MENU";
    let pastaCadastroEdicao = "";

    let retornoAntesPix = null;
    let contextoPixAtual = null;
    let payloadPixAtual = "";

    let clienteAtual = null;
    let pedidoTmp = null;
    let ultimoContratoSessao = null;

    let contratosListaAtual = [];
    let contratoAbertoMeta = null;
    let contratoHistoricoDados = null;
    let emailBuscaContratoAtual = "";

    let compCliente = null;
    let compParcelasOpcoes = [];
    let compEhPdfOriginal = false;
    let compImagemDataUrl = null;
    let compImagemLargura = 0;
    let compImagemAltura = 0;
    let compPdfBlob = null;
    let compPdfFile = null;
    let compPdfNome = "";
    let compPdfDirty = false;

    let salvandoCadastro = false;
    let salvandoContrato = false;
    let enviandoComprovante = false;
    let timerToast = null;
    let timerCopiarQr = null;
    let timerCopiarChave = null;

    // Estado do acesso oculto e painel admin
    let contadorToquesFotoAdmin = 0;
    let timerResetToquesAdmin = null;
    let adminSessaoLiberada = false;
    let adminAuthCache = null;
    let adminModoPrimeiroAcesso = false;
    let adminClienteEncontrado = null;
    let adminConfirmacaoParcelaKey = "";
    let eventoPromptPwa = null;

    // ================= UTILITÁRIOS DE COR, TEMA, PWA E WHATSAPP =================
    function hexParaRgb(hex) {
      const m = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(String(hex || "").trim());
      if (!m) return null;
      return [parseInt(m[1], 16), parseInt(m[2], 16), parseInt(m[3], 16)];
    }

    function validarHexCor(hex, fallback) {
      const limpo = String(hex || "").trim();
      return /^#[0-9a-fA-F]{6}$/.test(limpo) ? limpo.toLowerCase() : fallback;
    }

    function luminanciaRgb(rgb) {
      if (!rgb) return 0;
      return (0.299 * rgb[0]) + (0.587 * rgb[1]) + (0.114 * rgb[2]);
    }

    function ajustarBrilhoHex(hex, fator) {
      const rgb = hexParaRgb(hex);
      if (!rgb) return hex;
      const clamped = rgb.map(c => Math.max(0, Math.min(255, Math.round(c * fator))));
      return `#${clamped.map(c => c.toString(16).padStart(2, "0")).join("")}`;
    }

    // Garante leitura nítida sobre o papel branco do PDF mesmo se a cor escolhida for muito clara
    function corParaPdfLegivel(hex, fallbackRgb) {
      const rgb = hexParaRgb(hex);
      if (!rgb) return fallbackRgb;
      if (luminanciaRgb(rgb) > 175) {
        return rgb.map(c => Math.max(0, Math.round(c * 0.62)));
      }
      return rgb;
    }

    function normalizarTema(t) {
      const base = TEMAS_PRONTOS.PADRAO;
      const corFundo = validarHexCor(t?.corFundo, base.corFundo);
      const corCabecalho = validarHexCor(t?.corCabecalho, base.corCabecalho);
      const corPrimaria = validarHexCor(t?.corPrimaria, base.corPrimaria);
      const corDestaque = validarHexCor(t?.corDestaque, base.corDestaque);
      const corBordaFoto = validarHexCor(t?.corBordaFoto, base.corBordaFoto);
      return {
        corFundo,
        corCabecalho,
        corPrimaria,
        corDestaque,
        corBordaFoto,
        claro: Boolean(t?.claro),
        sincronizarPdf: t?.sincronizarPdf !== false
      };
    }

    function normalizarConfigEmpresa(c) {
      const jurosNum = Number(c?.jurosPercentual);
      const maxParcNum = Number(c?.maxParcelas);
      return {
        jurosPercentual: (Number.isFinite(jurosNum) && jurosNum >= 0 && jurosNum <= 500) ? Math.round(jurosNum) : 100,
        maxParcelas: (Number.isFinite(maxParcNum) && maxParcNum >= 2 && maxParcNum <= 12) ? Math.round(maxParcNum) : 6,
        chavePixExibicao: String(c?.chavePixExibicao || PIX_EMPRESA.chaveExibicao).trim() || "12991301885",
        whatsapp: String(c?.whatsapp ?? CONFIG_EMPRESA_PADRAO.whatsapp).replace(/\D/g, "").slice(0, 15)
      };
    }

    function aplicarTemaVisual(tema, salvarCache = false) {
      const t = normalizarTema(tema);
      temaAtualConfig = t;

      const root = document.documentElement;
      const rgbCab = hexParaRgb(t.corCabecalho) || [15, 23, 42];
      const rgbPrim = hexParaRgb(t.corPrimaria) || [5, 150, 105];
      const rgbDest = hexParaRgb(t.corDestaque) || [2, 132, 199];
      const ehClaro = Boolean(t.claro) || luminanciaRgb(hexParaRgb(t.corFundo)) > 165;

      root.style.setProperty("--cor-fundo", t.corFundo);
      root.style.setProperty("--cor-cabecalho", t.corCabecalho);
      root.style.setProperty("--cor-cabecalho-alpha", `rgba(${rgbCab[0]},${rgbCab[1]},${rgbCab[2]},0.95)`);
      root.style.setProperty("--cor-primaria", t.corPrimaria);
      root.style.setProperty("--cor-primaria-hover", ajustarBrilhoHex(t.corPrimaria, ehClaro ? 0.9 : 1.12));
      root.style.setProperty("--cor-primaria-texto", luminanciaRgb(rgbPrim) > 165 ? "#0f172a" : "#ffffff");
      root.style.setProperty("--cor-destaque", t.corDestaque);
      root.style.setProperty("--cor-destaque-hover", ajustarBrilhoHex(t.corDestaque, ehClaro ? 0.9 : 1.12));
      root.style.setProperty("--cor-destaque-texto", luminanciaRgb(rgbDest) > 165 ? "#0f172a" : "#ffffff");
      root.style.setProperty("--cor-borda-foto", t.corBordaFoto);
      root.style.setProperty("--esquema-cor", ehClaro ? "light" : "dark");
      root.setAttribute("data-tema-claro", ehClaro ? "true" : "false");

      const metaTheme = document.querySelector('meta[name="theme-color"]');
      if (metaTheme) metaTheme.setAttribute("content", t.corCabecalho);

      if (salvarCache) {
        try {
          localStorage.setItem(CACHE_TEMA_KEY, JSON.stringify(t));
        } catch (e) {}
      }

      atualizarManifestPwa();
    }

    // Identifica corretamente telefone, CPF, CNPJ, e-mail ou chave aleatória para montar o BR Code Pix
    function ehChaveTelefoneBr(chave) {
      const limpa = String(chave || "").trim();
      if (!limpa || limpa.includes("@") || /[a-zA-Z]/.test(limpa)) return false;
      if (/^\d{3}\.\d{3}\.\d{3}-\d{2}$/.test(limpa)) return false;
      if (/^\d{2}\.\d{3}\.\d{3}\/\d{4}-\d{2}$/.test(limpa)) return false;
      const digitos = limpa.replace(/\D/g, "");
      if (limpa.startsWith("+55") && (digitos.length === 12 || digitos.length === 13)) return true;
      if (digitos.length === 10) return true;
      if (digitos.length === 11) {
        if (limpa.includes("(")) return true;
        if (digitos[2] === "9") return true;
        if (validarCPF(digitos)) return false;
        return true;
      }
      return false;
    }

    function formatarChavePixParaBrCode(chave) {
      const limpa = String(chave || "").trim();
      if (!limpa) return "+5512991301885";
      if (limpa.startsWith("+") || limpa.includes("@") || /[a-zA-Z]/.test(limpa)) return limpa;
      const digitos = limpa.replace(/\D/g, "");
      if (ehChaveTelefoneBr(limpa)) {
        if (digitos.length === 10 || digitos.length === 11) return `+55${digitos}`;
        return `+${digitos}`;
      }
      return digitos || limpa;
    }

    // Desenha o QR Code Pix e atualiza o payload Copia e Cola com a chave vigente
    function renderizarQrCodePixAtual() {
      const valor = contextoPixAtual ? Number(contextoPixAtual.valor || 0) : 0;
      const txid = contextoPixAtual ? (contextoPixAtual.txid || "MMOPAG") : "MMOPAG";
      payloadPixAtual = montarPayloadPix({ valor, txid });

      const qrEl = document.getElementById("qrcodePix");
      const avisoOffline = document.getElementById("avisoQrOffline");
      if (!qrEl) return;

      qrEl.innerHTML = "";
      if (avisoOffline) avisoOffline.classList.add("hidden");

      if (typeof window.QRCode === "function") {
        try {
          new window.QRCode(qrEl, {
            text: payloadPixAtual,
            width: 210,
            height: 210,
            colorDark: "#020617",
            colorLight: "#ffffff",
            correctLevel: window.QRCode.CorrectLevel.M
          });
        } catch (e) {
          if (avisoOffline) avisoOffline.classList.remove("hidden");
        }
      } else if (avisoOffline) {
        avisoOffline.classList.remove("hidden");
      }
    }

    function atualizarTextosConfigEmpresa() {
      PIX_EMPRESA.chaveExibicao = configEmpresaAtual.chavePixExibicao || "12991301885";
      PIX_EMPRESA.chaveBrCode = formatarChavePixParaBrCode(PIX_EMPRESA.chaveExibicao);

      const subParc = document.getElementById("subtituloMenuParcelado");
      if (subParc) {
        subParc.textContent = `De 02 até ${padZeroNumero(configEmpresaAtual.maxParcelas)} parcelas com escolha de vencimento e contrato completo`;
      }

      const subOpcoes = document.getElementById("subtituloOpcoesParcelas");
      if (subOpcoes) {
        const j = Number(configEmpresaAtual.jurosPercentual ?? 0);
        subOpcoes.textContent = j > 0
          ? `Juros de ${padZeroNumero(j)}% sobre o valor original. Toque na opção desejada para ver todos os detalhes e datas.`
          : "Parcelamento sem juros sobre o valor original. Toque na opção desejada para ver todos os detalhes e datas.";
      }

      const pixDest = document.getElementById("pixChaveDestaque");
      if (pixDest) pixDest.textContent = PIX_EMPRESA.chaveExibicao;

      const pixLeg = document.getElementById("pixTelefoneLegenda");
      if (pixLeg) {
        pixLeg.textContent = ehChaveTelefoneBr(PIX_EMPRESA.chaveExibicao)
          ? "Chave Pix (Telefone) • marcondes mão na obra"
          : "Chave Pix oficial • marcondes mão na obra";
      }

      const btnChave = document.getElementById("btnCopiarChave");
      if (btnChave) {
        btnChave.innerHTML = `<span>🔑</span><span>Copiar Chave Pix (${escHtml(PIX_EMPRESA.chaveExibicao)})</span>`;
      }

      const empWhats = document.getElementById("empresaWhatsappResumo");
      if (empWhats) {
        const fmtWhats = formatarTelefoneExibicao(configEmpresaAtual.whatsapp);
        empWhats.textContent = fmtWhats || "Oculto na tela inicial";
      }

      // Se a tela do Pix estiver aberta quando a nuvem terminar de carregar, atualiza o QR Code na hora
      if (telaAtual === "telaPix" && contextoPixAtual) {
        renderizarQrCodePixAtual();
      }

      renderizarAreaRedesSociais();
    }

    function extrairDigitosWhatsappBrasil(valor) {
      const digitos = String(valor || "").replace(/\D/g, "");
      if (digitos.startsWith("55") && (digitos.length === 12 || digitos.length === 13)) {
        return digitos.slice(2);
      }
      return digitos.slice(0, 11);
    }

    function formatarTelefoneExibicao(valor) {
      const d = extrairDigitosWhatsappBrasil(valor);
      if (!d) return "";
      if (d.length === 11) return `(${d.slice(0, 2)}) ${d.slice(2, 7)}-${d.slice(7)}`;
      if (d.length === 10) return `(${d.slice(0, 2)}) ${d.slice(2, 6)}-${d.slice(6)}`;
      return d;
    }

    function normalizarLinkWhatsapp(valor) {
      const digitos = String(valor || "").replace(/\D/g, "");
      if (!digitos) return "";
      if (digitos.startsWith("55") && digitos.length >= 12) return `https://wa.me/${digitos}`;
      if (digitos.length >= 10 && digitos.length <= 11) return `https://wa.me/55${digitos}`;
      return `https://wa.me/${digitos}`;
    }

    function renderizarAreaRedesSociais() {
      const area = document.getElementById("areaRedesSociais");
      if (!area) return;

      const linkWhats = normalizarLinkWhatsapp(configEmpresaAtual.whatsapp);
      const telWhatsFmt = formatarTelefoneExibicao(configEmpresaAtual.whatsapp);

      const botoes = [];
      if (linkWhats) {
        botoes.push(`
          <a href="${escHtml(linkWhats)}" target="_blank" rel="noopener noreferrer"
             class="group flex items-center justify-center gap-2.5 py-3.5 px-4 rounded-2xl border border-[#25D366]/45 bg-[#25D366]/10 hover:bg-[#25D366]/20 hover:border-[#25D366] active:scale-[0.99] text-emerald-300 text-sm font-bold shadow-sm transition">
            <span class="w-7 h-7 rounded-full bg-[#25D366] flex items-center justify-center shadow-md shadow-[#25D366]/30 transition-transform group-hover:scale-105 shrink-0">
              <svg viewBox="0 0 32 32" class="w-5 h-5" aria-hidden="true">
                <path fill="#ffffff" fill-rule="evenodd" clip-rule="evenodd" d="M22.4 9.5a8.9 8.9 0 0 0-14 10.7L7.1 24.9l4.8-1.3a8.9 8.9 0 0 0 4.2 1.1h0a8.9 8.9 0 0 0 6.3-15.2zm-6.3 13.7h0a7.4 7.4 0 0 1-3.8-1l-.3-.2-2.8.7.8-2.7-.2-.3a7.4 7.4 0 1 1 6.3 3.5zm4.1-5.5c-.2-.1-1.3-.6-1.5-.7-.2-.1-.4-.1-.5.1-.2.2-.6.7-.7.9-.1.1-.3.2-.5.1-.2-.1-1-.4-1.8-1.1-.7-.6-1.1-1.3-1.2-1.6-.1-.2 0-.4.1-.5l.3-.4.2-.4c.1-.1 0-.3 0-.4-.1-.1-.5-1.2-.7-1.6-.2-.4-.4-.4-.5-.4h-.4c-.2 0-.4.1-.6.3-.2.2-.8.8-.8 1.9s.8 2.2.9 2.3c.1.1 1.6 2.4 3.8 3.4.5.2.9.4 1.3.5.5.2 1 .1 1.4.1.4-.1 1.3-.5 1.5-1 .2-.5.2-.9.1-1-.1-.1-.2-.2-.5-.3z"></path>
              </svg>
            </span>
            <span class="flex items-center gap-1.5 min-w-0">
              <span>WhatsApp</span>
              ${telWhatsFmt ? `<span class="text-xs font-semibold opacity-80 whitespace-nowrap">• ${escHtml(telWhatsFmt)}</span>` : ""}
            </span>
          </a>
        `);
      }

      const btnInstalarHtml = eventoPromptPwa
        ? `<button type="button" onclick="instalarAppPwa()" class="w-full py-3 px-4 rounded-xl border border-indigo-500/40 bg-slate-900/50 hover:border-indigo-400 text-indigo-300 text-xs sm:text-sm font-bold transition cursor-pointer flex items-center justify-center gap-2">
             <span>📲</span><span>Instalar aplicativo na tela inicial</span>
           </button>`
        : "";

      if (!botoes.length && !btnInstalarHtml) {
        area.innerHTML = "";
        return;
      }

      area.innerHTML = `
        <div class="space-y-3">
          ${botoes.length ? `<div class="grid grid-cols-1 gap-2.5">${botoes.join("")}</div>` : ""}
          ${btnInstalarHtml}
        </div>
      `;
    }

    let urlManifestPwaAtual = "";
    function atualizarManifestPwa() {
      try {
        const link = document.getElementById("manifestPwa");
        if (!link || typeof Blob !== "function") return;
        const iconeSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 192 192"><rect width="192" height="192" rx="38" fill="${temaAtualConfig.corCabecalho}"/><circle cx="96" cy="96" r="76" fill="none" stroke="${temaAtualConfig.corBordaFoto}" stroke-width="8"/><text x="96" y="112" text-anchor="middle" font-family="Arial,sans-serif" font-weight="800" font-size="54" fill="${temaAtualConfig.corBordaFoto}">MMO</text></svg>`;
        const iconeData = `data:image/svg+xml;charset=utf-8,${encodeURIComponent(iconeSvg)}`;
        const manifest = {
          name: "marcondes mão na obra — suporte de pagamentos",
          short_name: "Marcondes MMO",
          start_url: ".",
          display: "standalone",
          background_color: temaAtualConfig.corFundo,
          theme_color: temaAtualConfig.corCabecalho,
          icons: [{ src: iconeData, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" }]
        };
        if (urlManifestPwaAtual) URL.revokeObjectURL(urlManifestPwaAtual);
        urlManifestPwaAtual = URL.createObjectURL(new Blob([JSON.stringify(manifest)], { type: "application/manifest+json" }));
        link.href = urlManifestPwaAtual;
      } catch (e) {}
    }

    window.addEventListener("beforeinstallprompt", (ev) => {
      ev.preventDefault();
      eventoPromptPwa = ev;
      renderizarAreaRedesSociais();
    });

    window.instalarAppPwa = async () => {
      if (!eventoPromptPwa) {
        mostrarToast("Use o menu do navegador e toque em 'Adicionar à tela inicial'.", "info");
        return;
      }
      try {
        eventoPromptPwa.prompt();
        await eventoPromptPwa.userChoice;
        eventoPromptPwa = null;
        renderizarAreaRedesSociais();
      } catch (e) {}
    };

    async function carregarConfigSistemaDaNuvem() {
      try {
        const rawTema = localStorage.getItem(CACHE_TEMA_KEY);
        if (rawTema) {
          const tCache = normalizarTema(JSON.parse(rawTema));
          temaSalvoNuvem = tCache;
          aplicarTemaVisual(tCache, false);
        }
        const rawCfg = localStorage.getItem(CACHE_CONFIG_KEY);
        if (rawCfg) {
          configEmpresaAtual = normalizarConfigEmpresa(JSON.parse(rawCfg));
        }
      } catch (e) {}

      atualizarTextosConfigEmpresa();

      try {
        const snap = await get(ref(db, CONFIG_SISTEMA));
        if (!snap.exists() || !snap.val() || typeof snap.val() !== "object") return;
        const dados = snap.val();

        if (dados.tema && typeof dados.tema === "object") {
          temaSalvoNuvem = normalizarTema(dados.tema);
          aplicarTemaVisual(temaSalvoNuvem, true);
        }
        if (dados.empresa && typeof dados.empresa === "object") {
          configEmpresaAtual = normalizarConfigEmpresa(dados.empresa);
          try {
            localStorage.setItem(CACHE_CONFIG_KEY, JSON.stringify(configEmpresaAtual));
          } catch (e) {}
          atualizarTextosConfigEmpresa();
        }
        if (dados.adminAuth && dados.adminAuth.hash && dados.adminAuth.salt) {
          adminAuthCache = dados.adminAuth;
        }
      } catch (e) {}
    }

    // ================= GERAÇÃO DE ID ÚNICO DO CLIENTE (01 LETRA + 04 NÚMEROS, EX.: F2356) =================
    function normalizarIdCliente(valor) {
      const limpo = String(valor || "").toUpperCase().replace(/^ID\s*/i, "").replace(/[^A-Z0-9]/g, "");
      return /^[A-Z]\d{4}$/.test(limpo) ? limpo : "";
    }

    function sortearIdCliente() {
      const letras = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
      const letra = letras[Math.floor(Math.random() * letras.length)];
      const num = String(Math.floor(1000 + Math.random() * 9000));
      return `${letra}${num}`;
    }

    function montarPastaUnicaCliente(idCliente, nome) {
      const slug = slugPasta(nome);
      return idCliente ? `${idCliente}_${slug}` : slug;
    }

    function gerarIdContratoUnico(modo) {
      const prefixo = modo === "AVISTA" ? "CTR-AV-" : "CTR-PA-";
      const sufixo = String(Math.floor(100 + Math.random() * 900));
      return `${prefixo}${Date.now()}-${sufixo}`;
    }

    async function gerarIdClienteUnico() {
      for (let tentativa = 0; tentativa < 25; tentativa++) {
        const candidato = sortearIdCliente();
        try {
          const snap = await get(ref(db, `${IDS_CLIENTES}/${candidato}`));
          if (!snap.exists()) return candidato;
        } catch (e) {
          return candidato;
        }
      }
      return `${"ABCDEFGHIJKLMNOPQRSTUVWXYZ"[Math.floor(Math.random() * 26)]}${String(Date.now()).slice(-4)}`;
    }

    async function garantirIdClienteEPasta(clienteObj) {
      let idCliente = normalizarIdCliente(clienteObj?.idCliente || "");
      let pasta = String(clienteObj?.pasta || "").trim();

      if (!idCliente) {
        idCliente = await gerarIdClienteUnico();
      }
      if (!pasta) {
        pasta = montarPastaUnicaCliente(idCliente, clienteObj?.nome || "Cliente");
      }

      return { idCliente, pasta };
    }

    // ================= FOTO DE PERFIL =================
    window.aoFalharFotoPerfil = (imgEl) => {
      if (!imgEl) return;
      indiceFonteFoto += 1;
      if (indiceFonteFoto < FONTES_FOTO_PERFIL.length) {
        imgEl.src = FONTES_FOTO_PERFIL[indiceFonteFoto];
      } else {
        imgEl.classList.add("hidden");
        const fallback = document.getElementById("fallbackPerfilHeader");
        if (fallback) fallback.classList.remove("hidden");
      }
    };

    const imgHeaderInicial = document.getElementById("imgPerfilHeader");
    if (imgHeaderInicial && imgHeaderInicial.complete && imgHeaderInicial.naturalWidth === 0) {
      window.aoFalharFotoPerfil(imgHeaderInicial);
    }

    function desenharAvatarCircularPdf(img) {
      const size = 256;
      const centro = size / 2;
      const bordaLargura = 8;
      const raioAnel = centro - (bordaLargura / 2);
      const raioFoto = centro - bordaLargura;
      const diametroFoto = raioFoto * 2;

      const canvas = document.createElement("canvas");
      canvas.width = size;
      canvas.height = size;
      const ctx = canvas.getContext("2d");
      if (!ctx) return null;

      ctx.fillStyle = "#ffffff";
      ctx.fillRect(0, 0, size, size);

      ctx.save();
      ctx.beginPath();
      ctx.arc(centro, centro, raioFoto, 0, Math.PI * 2);
      ctx.closePath();
      ctx.clip();

      const nw = img.naturalWidth || img.width || 1;
      const nh = img.naturalHeight || img.height || 1;
      const lado = Math.min(nw, nh);
      const sx = (nw - lado) / 2;
      const sy = (nh - lado) / 2;
      ctx.drawImage(img, sx, sy, lado, lado, centro - raioFoto, centro - raioFoto, diametroFoto, diametroFoto);
      ctx.restore();

      ctx.beginPath();
      ctx.arc(centro, centro, raioAnel, 0, Math.PI * 2);
      ctx.lineWidth = bordaLargura;
      ctx.strokeStyle = "#facc15";
      ctx.stroke();

      ctx.beginPath();
      ctx.arc(centro, centro, centro - 1, 0, Math.PI * 2);
      ctx.lineWidth = 1.5;
      ctx.strokeStyle = "#cbd5e1";
      ctx.stroke();

      return canvas.toDataURL("image/jpeg", 0.92);
    }

    function carregarImagemCors(url, timeoutMs = 4000) {
      return new Promise((resolve, reject) => {
        let finalizado = false;
        const img = new Image();
        const timer = setTimeout(() => {
          if (finalizado) return;
          finalizado = true;
          reject(new Error("Tempo esgotado ao carregar foto."));
        }, timeoutMs);

        img.crossOrigin = "anonymous";
        img.referrerPolicy = "no-referrer";
        img.onload = () => {
          if (finalizado) return;
          finalizado = true;
          clearTimeout(timer);
          resolve(img);
        };
        img.onerror = () => {
          if (finalizado) return;
          finalizado = true;
          clearTimeout(timer);
          reject(new Error("Falha ao carregar foto com CORS."));
        };
        img.src = url;
      });
    }

    async function carregarImagemViaFetch(url, timeoutMs = 4000) {
      const controller = typeof AbortController === "function" ? new AbortController() : null;
      const timer = controller ? setTimeout(() => controller.abort(), timeoutMs) : null;
      let objectUrl = "";
      try {
        const resp = await fetch(url, {
          mode: "cors",
          credentials: "omit",
          referrerPolicy: "no-referrer",
          signal: controller ? controller.signal : undefined
        });
        if (!resp.ok) throw new Error("Resposta inválida ao baixar foto.");
        const blob = await resp.blob();
        objectUrl = URL.createObjectURL(blob);

        const img = await new Promise((resolve, reject) => {
          const el = new Image();
          el.onload = () => resolve(el);
          el.onerror = () => reject(new Error("Imagem baixada inválida."));
          el.src = objectUrl;
        });

        return desenharAvatarCircularPdf(img);
      } finally {
        if (timer) clearTimeout(timer);
        if (objectUrl) URL.revokeObjectURL(objectUrl);
      }
    }

    async function carregarFotoPerfilDataUrl() {
      if (fotoPerfilPdfCache) return fotoPerfilPdfCache;
      if (typeof navigator !== "undefined" && navigator.onLine === false) return null;
      if (fotoPerfilPdfPromise) return fotoPerfilPdfPromise;

      fotoPerfilPdfPromise = (async () => {
        for (const url of FONTES_FOTO_PDF) {
          try {
            const img = await carregarImagemCors(url, 3800);
            const dataUrl = desenharAvatarCircularPdf(img);
            if (dataUrl) {
              fotoPerfilPdfCache = dataUrl;
              return dataUrl;
            }
          } catch (e) {
            try {
              const dataUrl = await carregarImagemViaFetch(url, 3800);
              if (dataUrl) {
                fotoPerfilPdfCache = dataUrl;
                return dataUrl;
              }
            } catch (errFetch) {}
          }
        }
        return null;
      })().finally(() => {
        fotoPerfilPdfPromise = null;
      });

      return fotoPerfilPdfPromise;
    }

    // ================= UTILITÁRIOS DE SEGURANÇA E FORMATAÇÃO =================
    function alternarVisibilidadeFlex(el, mostrar) {
      if (!el) return;
      el.classList.toggle("hidden", !mostrar);
      el.classList.toggle("flex", mostrar);
    }

    function rolarParaTopo() {
      try {
        window.scrollTo(0, 0);
      } catch (e) {
        document.documentElement.scrollTop = 0;
        document.body.scrollTop = 0;
      }
    }

    function escHtml(valor) {
      return String(valor ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function naoQuebrarDataHoraHtml(texto) {
      const escapado = escHtml(texto);
      return escapado.replace(
        /(?:dia\s+)?\d{2}\/\d{2}\/\d{4}\s+às\s+\d{2}:\d{2}(?::\d{2})?/gi,
        (trecho) => `<span class="whitespace-nowrap inline-block">${trecho.replace(/\s+/g, "&nbsp;")}</span>`
      );
    }

    function naoQuebrarDataHoraTexto(texto) {
      return String(texto ?? "").replace(
        /(?:dia\s+)?\d{2}\/\d{2}\/\d{4}\s+às\s+\d{2}:\d{2}(?::\d{2})?/gi,
        (trecho) => trecho.replace(/\s+/g, "\u00a0")
      );
    }

    function sanitizarTextoPdf(texto) {
      return String(texto ?? "")
        .replace(/[—–]/g, "-")
        .replace(/[“”]/g, '"')
        .replace(/[‘’]/g, "'")
        .replace(/•/g, "-")
        .replace(/\u00a0/g, " ")
        .replace(/[^\x09\x0A\x0D\x20-\xFF]/g, "");
    }

    function mostrarToast(mensagem, tipo = "info") {
      const el = document.getElementById("toastNotificacao");
      if (!el) return;
      if (timerToast) clearTimeout(timerToast);

      const classes = {
        sucesso: "bg-emerald-950/95 border-emerald-500/60 text-emerald-200",
        erro: "bg-rose-950/95 border-rose-500/60 text-rose-200",
        aviso: "bg-amber-950/95 border-amber-500/60 text-amber-200",
        info: "bg-slate-900/95 border-sky-500/60 text-sky-200"
      };

      el.className = `fixed bottom-24 left-1/2 -translate-x-1/2 z-[60] w-[92%] max-w-md px-4 py-3 rounded-xl border text-sm font-semibold text-center shadow-2xl transition-all duration-200 ${classes[tipo] || classes.info}`;
      el.textContent = mensagem;
      el.classList.remove("hidden");

      timerToast = setTimeout(() => {
        el.classList.add("hidden");
      }, 3600);
    }

    async function fetchComTimeout(url, options = {}, timeoutMs = 60000) {
      const controller = typeof AbortController === "function" ? new AbortController() : null;
      const timer = controller ? setTimeout(() => controller.abort(), timeoutMs) : null;
      try {
        return await fetch(url, {
          ...options,
          signal: controller ? controller.signal : undefined
        });
      } catch (err) {
        if (err && err.name === "AbortError") {
          throw new Error("Tempo limite excedido ao comunicar com o servidor. Verifique sua internet e tente novamente.");
        }
        throw err;
      } finally {
        if (timer) clearTimeout(timer);
      }
    }

    function copiarTextoSeguro(texto) {
      try {
        const ta = document.createElement("textarea");
        ta.value = String(texto);
        ta.setAttribute("readonly", "");
        ta.style.position = "fixed";
        ta.style.top = "-9999px";
        ta.style.left = "-9999px";
        ta.style.opacity = "0";
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        ta.setSelectionRange(0, ta.value.length);
        const ok = document.execCommand("copy");
        document.body.removeChild(ta);
        return ok;
      } catch (e) {
        return false;
      }
    }

    async function copiarTextoSeguroAsync(texto) {
      if (copiarTextoSeguro(texto)) return true;
      try {
        if (navigator.clipboard && typeof navigator.clipboard.writeText === "function") {
          await navigator.clipboard.writeText(String(texto));
          return true;
        }
      } catch (e) {}
      return false;
    }

    function baixarBlobNoNavegador(blob, nomeArquivo) {
      try {
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = nomeArquivo || "contrato.pdf";
        document.body.appendChild(a);
        a.click();
        setTimeout(() => {
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
        }, 1200);
        return true;
      } catch (e) {
        return false;
      }
    }

    function criarArquivoPdfSeguro(blob, nomePdf) {
      try {
        if (typeof File === "function") {
          return new File([blob], nomePdf, { type: "application/pdf" });
        }
      } catch (e) {}
      return blob;
    }

    function validarCPF(cpfStr) {
      const cpf = String(cpfStr || "").replace(/\D/g, "");
      if (cpf.length !== 11 || /^(\d)\1{10}$/.test(cpf)) return false;
      let soma = 0;
      for (let i = 0; i < 9; i++) soma += parseInt(cpf[i], 10) * (10 - i);
      let d1 = (soma * 10) % 11;
      if (d1 === 10) d1 = 0;
      if (d1 !== parseInt(cpf[9], 10)) return false;
      soma = 0;
      for (let i = 0; i < 10; i++) soma += parseInt(cpf[i], 10) * (11 - i);
      let d2 = (soma * 10) % 11;
      if (d2 === 10) d2 = 0;
      return d2 === parseInt(cpf[10], 10);
    }

    function validarTelefone(telStr) {
      const tel = String(telStr || "").replace(/\D/g, "");
      if (tel.length < 10 || tel.length > 11) return false;
      const ddd = parseInt(tel.slice(0, 2), 10);
      return ddd >= 11 && ddd <= 99;
    }

    function validarEmail(email) {
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(String(email || "").trim());
    }

    function mascararCPF(cpf) {
      const d = String(cpf || "").replace(/\D/g, "");
      if (d.length !== 11) return cpf || "-";
      return `***.${d.slice(3, 6)}.${d.slice(6, 9)}-**`;
    }

    function clienteCadastroCompleto(c) {
      if (!c) return false;
      const cpf = String(c.cpf || "").replace(/\D/g, "");
      const end = String(c.endereco || "").trim();
      const tel = String(c.telefone || "").replace(/\D/g, "");
      return Boolean(c.nome && c.email && cpf.length === 11 && tel.length >= 10 && end && end !== "-");
    }

    function slugPasta(nome) {
      return String(nome || "Cliente").trim().replace(/\s+/g, "_").replace(/[^\wÀ-ÿ-]/g, "") || "Cliente";
    }

    function slugArquivo(texto) {
      return String(texto || "cliente")
        .normalize("NFD").replace(/[\u0300-\u036f]/g, "")
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, "_")
        .replace(/^_+|_+$/g, "")
        .slice(0, 28) || "cliente";
    }

    function chaveEmail(email) {
      return String(email || "").trim().toLowerCase().replace(/[.#$\[\]\/]/g, "_");
    }

    function formatarReal(v) {
      return Number(v || 0).toLocaleString("pt-BR", { style: "currency", currency: "BRL" });
    }

    function formatarRealSemNbsp(v) {
      return formatarReal(v).replace(/\u00a0/g, " ");
    }

    function formatarTamanhoArquivo(bytes) {
      const b = Number(bytes || 0);
      if (b < 1024) return `${b} B`;
      if (b < 1024 * 1024) return `${(b / 1024).toFixed(1).replace(".", ",")} KB`;
      return `${(b / (1024 * 1024)).toFixed(2).replace(".", ",")} MB`;
    }

    function formatarCepStr(valor) {
      const d = String(valor || "").replace(/\D/g, "").slice(0, 8);
      if (d.length > 5) return `${d.slice(0, 5)}-${d.slice(5)}`;
      return d;
    }

    // Acrescenta zero à esquerda automaticamente para números de 01 até 09
    function padZeroNumero(valor) {
      const n = Number(valor);
      if (Number.isFinite(n) && n >= 1 && n <= 9 && Number.isInteger(n)) {
        return `0${n}`;
      }
      return String(valor ?? "");
    }

    // Converte sigla de estado (ex.: SP) para o nome completo (ex.: São Paulo)
    function obterNomeEstado(ufOuNome) {
      const limpo = String(ufOuNome || "").trim();
      if (!limpo) return "";
      return ESTADOS_BRASIL[limpo.toUpperCase()] || limpo;
    }

    // Acrescenta zero à esquerda para números isolados de 1 a 9 (sem alterar CEPs, datas ou decimais)
    function formatarNumerosEnderecoComZero(texto) {
      const s = String(texto || "");
      if (!s) return "";
      return s.replace(/(^|[^\d.,\/:\-])([1-9])(?=($|[^\d.,\/:\-]|[.,](?!\d)|-(?!\d)))/g, "$10$2");
    }

    // Expande abreviações comuns em logradouros e complementos para manter tudo por extenso
    function expandirAbreviacoesEndereco(texto) {
      let s = String(texto || "").trim();
      if (!s) return "";

      const substituicoes = [
        [/^Av\.?\s+/i, "Avenida "],
        [/\bAv\.\s+/gi, "Avenida "],
        [/^R\.?\s+(?=[A-Za-zÀ-ÿ0-9])/i, "Rua "],
        [/\bR\.\s+(?=[A-Za-zÀ-ÿ0-9])/gi, "Rua "],
        [/\bTv\.?\s+/gi, "Travessa "],
        [/\bTrav\.?\s+/gi, "Travessa "],
        [/\bAl\.?\s+/gi, "Alameda "],
        [/\bEstr\.?\s+/gi, "Estrada "],
        [/\bRod\.?\s+/gi, "Rodovia "],
        [/\bP[çc]\.?\s+/gi, "Praça "],
        [/\bMal\.?\s+/gi, "Marechal "],
        [/\bCel\.?\s+/gi, "Coronel "],
        [/\bGen\.?\s+/gi, "General "],
        [/\bSgt\.?\s+/gi, "Sargento "],
        [/\bCap\.?\s+/gi, "Capitão "],
        [/\bPres\.?\s+/gi, "Presidente "],
        [/\bGov\.?\s+/gi, "Governador "],
        [/\bDep\.?\s+/gi, "Deputado "],
        [/\bEng\.?\s+/gi, "Engenheiro "],
        [/\bProf\.?\s+/gi, "Professor "],
        [/\bDr\.?\s+/gi, "Doutor "],
        [/\bPe\.?\s+/gi, "Padre "],
        [/\bSto\.?\s+/gi, "Santo "],
        [/\bSta\.?\s+/gi, "Santa "],
        [/\bJd\.?\s+/gi, "Jardim "],
        [/\bPq\.?\s+/gi, "Parque "],
        [/\bVl\.?\s+/gi, "Vila "],
        [/\bRes\.?\s+/gi, "Residencial "],
        [/\bCond\.?\s+/gi, "Condomínio "],
        [/\bEd\.?\s+/gi, "Edifício "],
        [/\bConj\.?\s+/gi, "Conjunto "],
        [/\bApto\.?\s*(?=\d)/gi, "Apartamento "],
        [/\bApto\.?(?=\s|$|,)/gi, "Apartamento"],
        [/\bAp\.?\s*(?=\d)/gi, "Apartamento "],
        [/\bAp\.?(?=\s|$|,)/gi, "Apartamento"],
        [/\bBl\.?\s+/gi, "Bloco "],
        [/\bSl\.?\s+/gi, "Sala "],
        [/\bLj\.?\s+/gi, "Loja "],
        [/\bQd\.?\s+/gi, "Quadra "],
        [/\bLt\.?\s+/gi, "Lote "],
        [/\bKm\.?\s+/gi, "Quilômetro "],
        [/\bS\/?N\b/gi, "Sem número"],
        [/\bN[º°o\.]?\s*(?=\d)/gi, "Número "]
      ];

      substituicoes.forEach(([regex, troca]) => {
        s = s.replace(regex, troca);
      });

      return s.replace(/\s{2,}/g, " ").trim();
    }

    function formatarNumeroPrincipalEndereco(valor) {
      const limpo = String(valor || "")
        .trim()
        .replace(/^n[úu]mero\s*/i, "")
        .replace(/^n[º°o\.]?\s*/i, "")
        .trim();
      if (!limpo) return "";
      if (/^(s\/?n|sem\s+n[úu]mero)$/i.test(limpo)) return "Sem número";
      return formatarNumerosEnderecoComZero(limpo);
    }

    window.formatarCampoEnderecoComZero = (input) => {
      if (!input) return;
      const valor = String(input.value || "").trim();
      if (!valor) return;
      if (input.id === "cadPadraoNumero" || input.id === "cadAptoNumeroCondominio") {
        input.value = formatarNumeroPrincipalEndereco(valor);
      } else if (input.id === "cadAptoNumero") {
        const semPrefixo = expandirAbreviacoesEndereco(valor).replace(/^apartamento\s*:?\s*/i, "").trim();
        input.value = formatarNumeroPrincipalEndereco(semPrefixo);
      } else {
        input.value = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(valor));
      }
    };

    // Usa sempre um único título ("Torre" ou "Bloco"), eliminando repetições e o rótulo duplo "Torre / Bloco"
    function normalizarTorreOuBloco(valor) {
      let limpo = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(valor))
        .replace(/^torre\s*\/\s*bloco(?:\s*[:\-]\s*|\s+)/i, "")
        .trim();
      if (!limpo) return null;

      const matchTorre = limpo.match(/^torre(?:\s*[:\-]\s*|\s+)(.+)$/i);
      if (matchTorre && matchTorre[1].trim()) {
        return { rotulo: "Torre", valor: formatarNumeroPrincipalEndereco(matchTorre[1].trim()) };
      }

      const matchBloco = limpo.match(/^bloco(?:\s*[:\-]\s*|\s+)(.+)$/i);
      if (matchBloco && matchBloco[1].trim()) {
        return { rotulo: "Bloco", valor: formatarNumeroPrincipalEndereco(matchBloco[1].trim()) };
      }

      return { rotulo: "Torre", valor: formatarNumeroPrincipalEndereco(limpo) };
    }

    function mapearTipoLegado(tipo) {
      if (TIPOS_ENDERECO[tipo]) return tipo;
      if (tipo === "CONDOMINIO_CASA") return "CASA";
      if (tipo === "COMERCIO") return "LOJA";
      return "";
    }

    // Monta as partes detalhadas e sem abreviações do endereço (novos e legados)
    function obterPartesEnderecoDetalhado(enderecoBruto, enderecoDetalhes = null) {
      if (enderecoDetalhes && typeof enderecoDetalhes === "object" && (enderecoDetalhes.cidade || enderecoDetalhes.logradouro || enderecoDetalhes.cep)) {
        const tipoMapeado = mapearTipoLegado(enderecoDetalhes.tipo);
        const tipoRotulo = String(enderecoDetalhes.tipoRotulo || TIPOS_ENDERECO[tipoMapeado]?.rotulo || "").trim();
        const logradouro = expandirAbreviacoesEndereco(enderecoDetalhes.logradouro || "");
        const bairro = expandirAbreviacoesEndereco(enderecoDetalhes.bairro || "");
        const cidade = String(enderecoDetalhes.cidade || "").trim();
        const estado = obterNomeEstado(enderecoDetalhes.estadoNome || enderecoDetalhes.uf || "");
        const cep = formatarCepStr(enderecoDetalhes.cep || "");
        const complemento = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(enderecoDetalhes.complemento || ""));

        const partes = [];
        if (logradouro) partes.push({ rotulo: "Logradouro", valor: logradouro });

        if (tipoMapeado === "APARTAMENTO") {
          const numCond = formatarNumeroPrincipalEndereco(enderecoDetalhes.numeroCondominio || "");
          const nomeCondRaw = expandirAbreviacoesEndereco(enderecoDetalhes.nomeCondominio || "")
            .replace(/^condom[ií]nio\s*:?\s*/i, "").trim();
          const torreInfo = normalizarTorreOuBloco(enderecoDetalhes.torre || "");
          const aptoRaw = formatarNumeroPrincipalEndereco(
            expandirAbreviacoesEndereco(String(enderecoDetalhes.apartamento || ""))
              .replace(/^apartamento\s*:?\s*/i, "")
              .trim()
          );

          if (numCond) partes.push({ rotulo: "Número do condomínio", valor: numCond });
          if (nomeCondRaw) partes.push({ rotulo: "Condomínio", valor: nomeCondRaw });
          if (torreInfo) partes.push(torreInfo);
          if (aptoRaw) partes.push({ rotulo: "Apartamento", valor: aptoRaw });
        } else {
          const num = formatarNumeroPrincipalEndereco(enderecoDetalhes.numero || enderecoDetalhes.numeroCasa || "");
          if (num) partes.push({ rotulo: "Número", valor: num });
        }

        if (complemento) partes.push({ rotulo: "Complemento", valor: complemento });
        if (bairro) partes.push({ rotulo: "Bairro", valor: bairro });
        if (cidade) partes.push({ rotulo: "Cidade", valor: cidade });
        if (estado) partes.push({ rotulo: "Estado", valor: estado });
        if (cep) partes.push({ rotulo: "Código de Endereçamento Postal (CEP)", valor: cep });

        return { partes, tipoLocal: tipoRotulo };
      }

      const brutoLimpo = String(enderecoBruto || "")
        .replace(/\u00a0/g, " ")
        .replace(/[—–]/g, "-")
        .replace(/\s+/g, " ")
        .trim();
      if (!brutoLimpo || brutoLimpo === "-") {
        return { partes: [], tipoLocal: "" };
      }

      if (/Logradouro:/i.test(brutoLimpo) && /Cidade:/i.test(brutoLimpo) && /Estado:/i.test(brutoLimpo)) {
        const tipoMatch = brutoLimpo.match(/\s*-\s*Tipo do local:\s*(.+)$/i);
        const semTipo = tipoMatch ? brutoLimpo.replace(tipoMatch[0], "").trim() : brutoLimpo;
        const segmentos = semTipo.split(/\s+-\s+/);
        const partesExist = [];
        segmentos.forEach((seg) => {
          const idx = seg.indexOf(":");
          if (idx > 0) {
            const rot = seg.slice(0, idx).trim();
            let val = seg.slice(idx + 1).trim();

            if (/^(Torre\s*\/\s*Bloco|Torre|Bloco)$/i.test(rot)) {
              const torreNorm = normalizarTorreOuBloco(val);
              if (torreNorm) {
                if (/^Bloco$/i.test(rot) && torreNorm.rotulo === "Torre") {
                  partesExist.push({ rotulo: "Bloco", valor: torreNorm.valor });
                } else {
                  partesExist.push(torreNorm);
                }
              }
              return;
            }

            if (/^Estado$/i.test(rot)) val = obterNomeEstado(val);
            else if (/^Código de Endereçamento Postal/i.test(rot)) val = formatarCepStr(val);
            else if (/^Condom[ií]nio$/i.test(rot)) val = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(val).replace(/^condom[ií]nio\s*:?\s*/i, "").trim());
            else if (/^Apartamento$/i.test(rot)) val = formatarNumeroPrincipalEndereco(expandirAbreviacoesEndereco(val).replace(/^apartamento\s*:?\s*/i, "").trim());
            else if (!/^CEP$/i.test(rot)) val = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(val));
            if (val) partesExist.push({ rotulo: rot, valor: val });
          } else if (seg.trim()) {
            partesExist.push({ rotulo: "", valor: formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(seg.trim())) });
          }
        });
        return { partes: partesExist, tipoLocal: tipoMatch ? tipoMatch[1].trim() : "" };
      }

      let resto = brutoLimpo;
      let tipoLocal = "";
      const matchTipo = resto.match(/\s*\((Casa|Apartamento|Lanchonete|Restaurante|Loja\s*\/\s*Com[eé]rcio|Empresa\s*\/\s*Sala|Obra\s*\/\s*Terreno|Condom[ií]nio|Com[eé]rcio|Outro\s*local)\)\s*$/i);
      if (matchTipo) {
        tipoLocal = matchTipo[1].trim();
        resto = resto.replace(matchTipo[0], "").trim();
      }

      let cep = "";
      const matchCep = resto.match(/(?:[-,]\s*)?(?:C[óo]digo de Endere[çc]amento Postal\s*\(CEP\)|CEP)\s*:?\s*(\d{2}\.?\d{3}-?\d{3})/i);
      if (matchCep) {
        cep = formatarCepStr(matchCep[1]);
        resto = resto.replace(matchCep[0], "").replace(/[-,]\s*$/, "").trim();
      }

      let cidade = "";
      let estado = "";
      const matchCidadeUf = resto.match(/(?:[-,]\s*)?([A-Za-zÀ-ÿ\s]+?)\s*\/\s*([A-Z]{2})(?=\s*$)/);
      if (matchCidadeUf) {
        cidade = matchCidadeUf[1].trim();
        estado = obterNomeEstado(matchCidadeUf[2]);
        resto = resto.replace(matchCidadeUf[0], "").replace(/[-,]\s*$/, "").trim();
      }

      const blocos = resto.split(/\s+-\s+/).map(b => b.trim()).filter(Boolean);
      const partes = [];
      let bairro = "";
      if (blocos.length >= 2 && cidade && !/^(n[º°o\.]|cond|torre|bloco|apto|apartamento|sala|loja|quadra|lote)/i.test(blocos[blocos.length - 1]) && !/,/.test(blocos[blocos.length - 1])) {
        bairro = expandirAbreviacoesEndereco(blocos.pop().replace(/^Bairro\s*:?\s*/i, "").trim());
      }

      const ehTipoApto = /apartamento/i.test(tipoLocal);
      blocos.forEach((bloco, idx) => {
        const subItens = bloco.split(",").map(x => x.trim()).filter(Boolean);
        subItens.forEach((sub, subIdx) => {
          const exp = expandirAbreviacoesEndereco(sub);
          if (/^Bairro\s+/i.test(exp) && !bairro) {
            bairro = exp.replace(/^Bairro\s*:?\s*/i, "").trim();
          } else if (/^Condom[ií]nio\b/i.test(exp)) {
            partes.push({ rotulo: "Condomínio", valor: formatarNumerosEnderecoComZero(exp.replace(/^Condom[ií]nio\s*:?\s*/i, "").trim()) });
          } else if (/^(Torre|Bloco)\b/i.test(exp)) {
            const torreNorm = normalizarTorreOuBloco(exp);
            if (torreNorm) partes.push(torreNorm);
          } else if (/^Apartamento\b/i.test(exp)) {
            partes.push({ rotulo: "Apartamento", valor: formatarNumeroPrincipalEndereco(exp.replace(/^Apartamento\s*:?\s*/i, "").trim()) });
          } else if (/^(N[úu]mero\s+|Sem n[úu]mero$|\d)/i.test(exp) && idx === 0 && subIdx > 0) {
            partes.push({ rotulo: ehTipoApto ? "Número do condomínio" : "Número", valor: formatarNumeroPrincipalEndereco(exp) });
          } else if (idx === 0 && subIdx === 0) {
            partes.push({ rotulo: "Logradouro", valor: formatarNumerosEnderecoComZero(exp) });
          } else {
            partes.push({ rotulo: "Complemento", valor: formatarNumerosEnderecoComZero(exp) });
          }
        });
      });

      if (bairro) partes.push({ rotulo: "Bairro", valor: bairro });
      if (cidade) partes.push({ rotulo: "Cidade", valor: cidade });
      if (estado) partes.push({ rotulo: "Estado", valor: estado });
      if (cep) partes.push({ rotulo: "Código de Endereçamento Postal (CEP)", valor: cep });

      return { partes, tipoLocal };
    }

    function formatarEnderecoDetalhado(enderecoBruto, enderecoDetalhes = null, incluirTipoLocal = true) {
      const { partes, tipoLocal } = obterPartesEnderecoDetalhado(enderecoBruto, enderecoDetalhes);
      if (!partes.length) return String(enderecoBruto || "-").trim() || "-";
      const lista = partes.map(p => (p.rotulo ? `${p.rotulo}: ${p.valor}` : p.valor));
      if (incluirTipoLocal && tipoLocal) {
        lista.push(`Tipo do local: ${tipoLocal}`);
      }
      return lista.join(" - ");
    }

    function formatarEnderecoSemQuebra(enderecoBruto, enderecoDetalhes = null, incluirTipoLocal = true) {
      const { partes, tipoLocal } = obterPartesEnderecoDetalhado(enderecoBruto, enderecoDetalhes);
      if (!partes.length) return String(enderecoBruto || "-").trim() || "-";
      const itens = [...partes];
      if (incluirTipoLocal && tipoLocal) {
        itens.push({ rotulo: "Tipo do local", valor: tipoLocal });
      }
      const travarPar = (rotulo, valor) => {
        const limpoRot = String(rotulo || "").trim();
        const limpoVal = String(valor || "").trim();
        if (!limpoRot) {
          return limpoVal.length <= 48 ? limpoVal.replace(/ +/g, "\u00a0") : limpoVal;
        }
        const completo = `${limpoRot}: ${limpoVal}`;
        if (completo.length <= 48) {
          return completo.replace(/ +/g, "\u00a0");
        }
        const palavrasVal = limpoVal.split(/\s+/).filter(Boolean);
        const primeira = palavrasVal.shift() || "";
        const resto = palavrasVal.join(" ");
        const inicio = `${limpoRot.replace(/ +/g, "\u00a0")}:\u00a0${primeira}`;
        return resto ? `${inicio} ${resto}` : inicio;
      };
      return itens.map(p => travarPar(p.rotulo, p.valor)).join(" -\u00a0");
    }

    function formatarEnderecoHtml(enderecoBruto, enderecoDetalhes = null, incluirTipoLocal = true) {
      const { partes, tipoLocal } = obterPartesEnderecoDetalhado(enderecoBruto, enderecoDetalhes);
      if (!partes.length) return escHtml(enderecoBruto || "-");
      const itens = [...partes];
      if (incluirTipoLocal && tipoLocal) {
        itens.push({ rotulo: "Tipo do local", valor: tipoLocal });
      }
      return itens.map((p, idx) => {
        const prefixo = idx > 0 ? " -&nbsp;" : "";
        if (!p.rotulo) {
          const val = String(p.valor || "").trim();
          return val.length <= 48
            ? `${prefixo}<span class="inline-block whitespace-nowrap">${escHtml(val).replace(/ +/g, "&nbsp;")}</span>`
            : `${prefixo}<span>${escHtml(val)}</span>`;
        }
        const completo = `${p.rotulo}: ${p.valor}`;
        if (completo.length <= 48) {
          return `${prefixo}<span class="inline-block whitespace-nowrap">${escHtml(completo).replace(/ +/g, "&nbsp;")}</span>`;
        }
        const palavrasVal = String(p.valor || "").trim().split(/\s+/).filter(Boolean);
        const primeira = palavrasVal.shift() || "";
        const resto = palavrasVal.join(" ");
        const inicioHtml = `<span class="whitespace-nowrap">${escHtml(p.rotulo).replace(/ +/g, "&nbsp;")}:&nbsp;${escHtml(primeira)}</span>`;
        return `${prefixo}<span>${inicioHtml}${resto ? ` ${escHtml(resto)}` : ""}</span>`;
      }).join("");
    }

    // ================= MÁSCARAS DE ENTRADA =================
    window.mascaraCPF = (input) => {
      if (!input) return;
      let v = input.value.replace(/\D/g, "").slice(0, 11);
      v = v.replace(/(\d{3})(\d)/, "$1.$2")
           .replace(/(\d{3})(\d)/, "$1.$2")
           .replace(/(\d{3})(\d{1,2})$/, "$1-$2");
      input.value = v;
    };

    window.mascaraCEP = (input) => {
      if (!input) return;
      input.value = formatarCepStr(input.value);
    };

    window.mascaraTelefone = (input) => {
      if (!input) return;
      let v = input.value.replace(/\D/g, "").slice(0, 11);
      if (v.length <= 10) {
        v = v.replace(/(\d{2})(\d)/, "($1) $2").replace(/(\d{4})(\d)/, "$1-$2");
      } else {
        v = v.replace(/(\d{2})(\d)/, "($1) $2").replace(/(\d{5})(\d)/, "$1-$2");
      }
      input.value = v;
    };

    window.mascaraMoeda = (input) => {
      if (!input) return;
      const digitos = String(input.value || "").replace(/\D/g, "");
      if (!digitos) {
        input.value = "";
        return;
      }
      const numero = parseInt(digitos, 10) / 100;
      input.value = numero > 0 ? formatarRealSemNbsp(numero) : "";
    };

    function obterValorMoeda(input) {
      const digitos = String(input?.value || "").replace(/\D/g, "");
      if (!digitos) return 0;
      return parseInt(digitos, 10) / 100;
    }

    function definirValorMoeda(input, valor) {
      if (!input) return;
      const n = Number(valor || 0);
      input.value = n > 0 ? formatarRealSemNbsp(n) : "";
    }

    // ================= FUNÇÕES DE DATA, HORA E ARREDONDAMENTO EXATO DE PARCELAS =================
    function hojeLocalISO() {
      const d = new Date();
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, "0");
      const dia = String(d.getDate()).padStart(2, "0");
      return `${y}-${m}-${dia}`;
    }

    function normalizarHora(horaStr, fallback = "23:59") {
      const limpa = String(horaStr || "").trim().slice(0, 5);
      if (/^\d{2}:\d{2}$/.test(limpa)) return limpa;
      return fallback;
    }

    function formatarDataBR(isoDate) {
      if (!isoDate || !/^\d{4}-\d{2}-\d{2}$/.test(isoDate)) return isoDate || "-";
      const [y, m, d] = isoDate.split("-");
      return `${d}/${m}/${y}`;
    }

    function formatarDataHoraPorExtenso(isoString) {
      if (!isoString) return "data não informada";
      const d = new Date(isoString);
      if (isNaN(d.getTime())) return "data não informada";
      const data = d.toLocaleDateString("pt-BR", { day: "2-digit", month: "2-digit", year: "numeric" });
      const hora = d.toLocaleTimeString("pt-BR", { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      return `dia ${data} às ${hora}`;
    }

    function somarMesesDataISO(isoDate, meses) {
      const [y, m, d] = isoDate.split("-").map(Number);
      const alvoMes = (m - 1) + meses;
      const anoFinal = y + Math.floor(alvoMes / 12);
      const mesFinal = ((alvoMes % 12) + 12) % 12;
      const ultimoDiaMes = new Date(anoFinal, mesFinal + 1, 0).getDate();
      const diaFinal = Math.min(d, ultimoDiaMes);
      return `${anoFinal}-${String(mesFinal + 1).padStart(2, "0")}-${String(diaFinal).padStart(2, "0")}`;
    }

    function montarDataLocal(isoDate, horaStr = "23:59") {
      const [y, m, d] = String(isoDate).split("-").map(Number);
      const [hh, mm] = normalizarHora(horaStr, "23:59").split(":").map(Number);
      return new Date(y, m - 1, d, hh, mm, 59);
    }

    // Ajusta eventual diferença de centavos na última parcela para que a soma bata exatamente com o total
    function calcularCronogramaParcelas(dataPrimeiraISO, horaStr, numParcelas, valorParcela, totalFinal = null) {
      const hora = normalizarHora(horaStr, "23:59");
      const lista = [];
      const totalCents = totalFinal !== null ? Math.round(Number(totalFinal) * 100) : null;
      const parcCents = Math.round(Number(valorParcela) * 100);
      let acumuladoCents = 0;

      for (let i = 1; i <= numParcelas; i++) {
        const vencISO = somarMesesDataISO(dataPrimeiraISO, i - 1);
        const dtLocal = montarDataLocal(vencISO, hora);
        let valCents = parcCents;
        if (totalCents !== null && i === numParcelas) {
          const ajuste = totalCents - acumuladoCents;
          if (ajuste > 0) valCents = ajuste;
        }
        acumuladoCents += valCents;
        const valorItem = Number((valCents / 100).toFixed(2));
        lista.push({
          numero: i,
          vencimento: vencISO,
          horaVencimento: hora,
          vencimentoISO: dtLocal.toISOString(),
          textoExtenso: `dia ${formatarDataBR(vencISO)} às ${hora}`,
          valor: valorItem,
          valorFormatado: formatarRealSemNbsp(valorItem)
        });
      }
      return lista;
    }

    function descreverCondicaoParcelas(cronograma, numParcelas, valorParcela) {
      const totalP = Number(numParcelas || 1);
      if (totalP <= 1) return "Pagamento único (01 parcela)";
      if (Array.isArray(cronograma) && cronograma.length === totalP) {
        const primeiro = Number(cronograma[0].valor || valorParcela || 0);
        const ultimo = Number(cronograma[totalP - 1].valor || valorParcela || 0);
        if (Math.abs(primeiro - ultimo) >= 0.005) {
          return `${padZeroNumero(totalP - 1)} de ${formatarRealSemNbsp(primeiro)} + 01 de ${formatarRealSemNbsp(ultimo)}`;
        }
      }
      return `${padZeroNumero(totalP)} parcelas de ${formatarRealSemNbsp(valorParcela)}`;
    }

    // ================= HASH SHA-256 =================
    function sha256Fallback(texto) {
      const rightRotate = (v, n) => (v >>> n) | (v << (32 - n));
      const maxWord = Math.pow(2, 32);
      const bytes = new TextEncoder().encode(String(texto));
      const bitLength = bytes.length * 8;

      const hash = [];
      const k = [];
      let primeCounter = 0;
      const isComposite = {};
      for (let candidate = 2; candidate < 320 && primeCounter < 64; candidate++) {
        if (!isComposite[candidate]) {
          for (let i = candidate * candidate; i < 320; i += candidate) isComposite[i] = true;
          if (primeCounter < 8) hash[primeCounter] = (Math.pow(candidate, 0.5) * maxWord) | 0;
          k[primeCounter++] = (Math.pow(candidate, 1 / 3) * maxWord) | 0;
        }
      }

      const padded = new Uint8Array(bytes.length + 1 + ((64 - ((bytes.length + 9) % 64)) % 64) + 8);
      padded.set(bytes);
      padded[bytes.length] = 0x80;
      const dv = new DataView(padded.buffer);
      dv.setUint32(padded.length - 8, Math.floor(bitLength / maxWord), false);
      dv.setUint32(padded.length - 4, bitLength >>> 0, false);

      for (let j = 0; j < padded.length; j += 64) {
        const w = new Array(64);
        for (let i = 0; i < 16; i++) w[i] = dv.getUint32(j + i * 4, false);
        for (let i = 16; i < 64; i++) {
          const s0 = rightRotate(w[i - 15], 7) ^ rightRotate(w[i - 15], 18) ^ (w[i - 15] >>> 3);
          const s1 = rightRotate(w[i - 2], 17) ^ rightRotate(w[i - 2], 19) ^ (w[i - 2] >>> 10);
          w[i] = (w[i - 16] + s0 + w[i - 7] + s1) | 0;
        }
        let [a, b, c, d, e, f, g, h] = hash;
        for (let i = 0; i < 64; i++) {
          const S1 = rightRotate(e, 6) ^ rightRotate(e, 11) ^ rightRotate(e, 25);
          const ch = (e & f) ^ (~e & g);
          const temp1 = (h + S1 + ch + k[i] + w[i]) | 0;
          const S0 = rightRotate(a, 2) ^ rightRotate(a, 13) ^ rightRotate(a, 22);
          const maj = (a & b) ^ (a & c) ^ (b & c);
          const temp2 = (S0 + maj) | 0;
          h = g; g = f; f = e; e = (d + temp1) | 0;
          d = c; c = b; b = a; a = (temp1 + temp2) | 0;
        }
        hash[0] = (hash[0] + a) | 0;
        hash[1] = (hash[1] + b) | 0;
        hash[2] = (hash[2] + c) | 0;
        hash[3] = (hash[3] + d) | 0;
        hash[4] = (hash[4] + e) | 0;
        hash[5] = (hash[5] + f) | 0;
        hash[6] = (hash[6] + g) | 0;
        hash[7] = (hash[7] + h) | 0;
      }

      let hex = "";
      for (let i = 0; i < 8; i++) {
        hex += (hash[i] >>> 0).toString(16).padStart(8, "0");
      }
      return hex;
    }

    async function sha256(texto) {
      try {
        if (window.crypto && window.crypto.subtle) {
          const enc = new TextEncoder().encode(String(texto));
          const digest = await window.crypto.subtle.digest("SHA-256", enc);
          return Array.from(new Uint8Array(digest)).map(b => b.toString(16).padStart(2, "0")).join("");
        }
      } catch (e) {}
      return sha256Fallback(texto);
    }

    // Expande abreviações e aplica zero à esquerda (01..09) nas cláusulas exibidas no PDF
    function detalharTextoClausulaPdf(texto) {
      return sanitizarTextoPdf(texto)
        .replace(/\bTaubaté\/SP\b/gi, "Taubaté, Estado de São Paulo")
        .replace(/\bCEP\s+(\d{2}\.?\d{3}-?\d{3})\b/gi, (_, cep) => `Código de Endereçamento Postal (CEP): ${formatarCepStr(cep)}`)
        .replace(/\bCPF:\s*/gi, "Cadastro de Pessoas Físicas (CPF): ")
        .replace(/\bCNPJ\s+(\d)/gi, "Cadastro Nacional da Pessoa Jurídica (CNPJ): $1")
        .replace(/\bMP\s+2\.200-2\/2001\b/gi, "Medida Provisória número 2.200-2 de 2001")
        .replace(/\bMedida Provisória\s+2\.200-2\/2001\b/gi, "Medida Provisória número 2.200-2 de 2001")
        .replace(/\bCDC\b/g, "Código de Defesa do Consumidor")
        .replace(/(par[aá]grafo\s+)([1-9])º/gi, "$10$2º")
        .replace(/(^|[^\d])([1-9])%/g, "$10$2%")
        .replace(/\bParcela\s+([1-9])\s+de\s+([1-9])\b/gi, (_, a, b) => `Parcela 0${a} de 0${b}`)
        .replace(/\bParcela\s+([1-9])\s+de\s+(\d{2,})\b/gi, (_, a, b) => `Parcela 0${a} de ${b}`)
        .replace(/\b(\d{2,})\s+de\s+([1-9])\b/gi, (_, a, b) => `${a} de 0${b}`)
        .replace(/\bhash\s+SHA-256\b/gi, "código criptográfico de verificação (SHA-256)")
        .replace(/Cadastro de Pessoas Físicas \(Cadastro de Pessoas Físicas \(CPF\)\)/gi, "Cadastro de Pessoas Físicas (CPF)")
        .replace(/Cadastro Nacional da Pessoa Jurídica \(Cadastro Nacional da Pessoa Jurídica \(CNPJ\)\)/gi, "Cadastro Nacional da Pessoa Jurídica (CNPJ)")
        .replace(/Código de Endereçamento Postal \(Código de Endereçamento Postal \(CEP\)\)/gi, "Código de Endereçamento Postal (CEP)");
    }

    function extrairClausulasParaPdf(textoRaw) {
      const normalizarTitulo = (s) => String(s || "")
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .toUpperCase()
        .trim();

      const secoes = [];
      let secaoAtual = null;
      const linhasRaw = String(textoRaw || "").split("\n");

      linhasRaw.forEach((raw) => {
        const texto = sanitizarTextoPdf(raw).trim();
        if (!texto) {
          if (secaoAtual && secaoAtual.linhas.length && secaoAtual.linhas[secaoAtual.linhas.length - 1].tipo !== "blank") {
            secaoAtual.linhas.push({ tipo: "blank", texto: "" });
          }
          return;
        }
        if (/^\d+\.\s+[A-ZÀ-Ú0-9]/.test(texto)) {
          secaoAtual = {
            tituloOriginal: texto,
            tituloNorm: normalizarTitulo(texto),
            linhas: []
          };
          secoes.push(secaoAtual);
          return;
        }
        if (secaoAtual) {
          secaoAtual.linhas.push({ tipo: "texto", texto });
        }
      });

      const secoesFiltradas = secoes.filter((s) => (
        !/^\d+\.\s+(DAS PARTES|DO PRECO|PRECO E CONDICOES|CRONOGRAMA)\b/.test(s.tituloNorm)
      ));

      if (!secoesFiltradas.length) {
        const fallback = [];
        linhasRaw.forEach((raw) => {
          const texto = sanitizarTextoPdf(raw).trim();
          if (!texto) {
            if (fallback.length && fallback[fallback.length - 1].tipo !== "blank") {
              fallback.push({ tipo: "blank", texto: "" });
            }
            return;
          }
          const ehTitulo = /^CONTRATO DE\s+/i.test(texto);
          const ehClausula = /^\d+\.\s+[A-ZÀ-Ú0-9]/.test(texto);
          fallback.push({
            tipo: ehTitulo ? "titulo" : (ehClausula ? "clausula" : "texto"),
            texto: detalharTextoClausulaPdf(texto)
          });
        });
        while (fallback.length && fallback[fallback.length - 1].tipo === "blank") {
          fallback.pop();
        }
        return fallback;
      }

      const ultima = secoesFiltradas[secoesFiltradas.length - 1];
      while (ultima && ultima.linhas.length) {
        const ultItem = ultima.linhas[ultima.linhas.length - 1];
        if (ultItem.tipo === "blank") {
          ultima.linhas.pop();
          continue;
        }
        const ln = ultItem.texto;
        const ehPrestador = /\bPRESTADOR\s*$/i.test(ln) && (ln.includes("-") || ln.length < 180);
        const ehContratante = /\bCONTRATANTE(?:\s*\(ACEITE ELETR[OÔ]NICO CONFIRMADO\))?\s*$/i.test(ln);
        const ehLocalData = /^(?:Cidade:\s*)?[^,\n]{2,80},\s*(?:Estado\s+(?:de|do|da)\s+[A-Za-zÀ-ÿ\s]+,\s*)?(?:dia\s+)?\d{2}\/\d{2}\/\d{4}\s+(?:às|as)\s+\d{2}:\d{2}(?::\d{2})?\.?\s*$/i.test(ln);
        if (ehPrestador || ehContratante || ehLocalData) {
          ultima.linhas.pop();
          continue;
        }
        break;
      }

      const podeJuntarProsa = (anterior, atual) => {
        if (!anterior || !atual) return false;
        if (anterior.tipo !== "texto" || atual.tipo !== "texto") return false;
        const tAnt = anterior.texto;
        const tAtu = atual.texto;
        if (/^-\s/.test(tAnt) || /^-\s/.test(tAtu)) return false;
        if (/^Modalidade contratada:/i.test(tAnt)) return false;
        if (/^(Chave Pix|Valor |Parcela )/i.test(tAnt) || /^(Chave Pix|Valor |Parcela )/i.test(tAtu)) return false;
        if (/:\s*$/.test(tAnt)) return false;
        return true;
      };

      const resultado = [];
      secoesFiltradas.forEach((sec, idx) => {
        while (sec.linhas.length && sec.linhas[sec.linhas.length - 1].tipo === "blank") {
          sec.linhas.pop();
        }
        const tituloSemNum = sec.tituloOriginal.replace(/^\d+\.\s*/, "").trim();
        resultado.push({
          tipo: "clausula",
          texto: `4.${idx + 1}. ${detalharTextoClausulaPdf(tituloSemNum)}`
        });

        const linhasMescladas = [];
        sec.linhas.forEach((item) => {
          if (item.tipo === "blank") {
            linhasMescladas.push(item);
            return;
          }
          const itemDet = { ...item, texto: detalharTextoClausulaPdf(item.texto) };
          const anterior = linhasMescladas[linhasMescladas.length - 1];
          if (podeJuntarProsa(anterior, itemDet)) {
            anterior.texto = `${anterior.texto} ${itemDet.texto}`;
          } else {
            linhasMescladas.push(itemDet);
          }
        });

        linhasMescladas.forEach((item) => resultado.push(item));
        if (idx < secoesFiltradas.length - 1) {
          resultado.push({ tipo: "blank", texto: "" });
        }
      });

      return resultado;
    }

    function montarGruposInlineContratante(cliente, endCliPartes) {
      const buscar = (rot) => {
        const achado = endCliPartes.partes.find(p => p.rotulo === rot);
        return achado ? achado.valor : "";
      };

      const logradouro = buscar("Logradouro");
      const numero = buscar("Número");
      const numeroCondominio = buscar("Número do condomínio");
      const condominio = buscar("Condomínio");
      const torreObj = endCliPartes.partes.find(p => p.rotulo === "Torre" || p.rotulo === "Bloco" || p.rotulo === "Torre / Bloco") || null;
      const apartamento = buscar("Apartamento");
      const complemento = buscar("Complemento");
      const bairro = buscar("Bairro");
      const cidade = buscar("Cidade");
      const estado = buscar("Estado");
      const cep = buscar("Código de Endereçamento Postal (CEP)");
      const tipoLocal = endCliPartes.tipoLocal;

      const usados = new Set([
        "Logradouro", "Número", "Número do condomínio", "Condomínio",
        "Torre", "Bloco", "Torre / Bloco", "Apartamento", "Complemento",
        "Bairro", "Cidade", "Estado", "Código de Endereçamento Postal (CEP)"
      ]);
      const extras = endCliPartes.partes.filter(p => !usados.has(p.rotulo));

      const grupos = [
        [
          ...(cliente.idCliente ? [{ rotulo: "ID do cliente", valor: cliente.idCliente, negritoValor: true, corValor: [15, 23, 42] }] : []),
          { rotulo: "Nome completo", valor: cliente.nome || "-", negritoValor: true, corValor: [15, 23, 42] },
          { rotulo: "Cadastro de Pessoas Físicas (CPF)", valor: cliente.cpf || "-" }
        ],
        [
          { rotulo: "Telefone", valor: cliente.telefone || "-" },
          { rotulo: "E-mail", valor: cliente.email || "-" }
        ]
      ];

      const pushGrupo = (lista) => {
        const validos = lista.filter(Boolean);
        if (validos.length) grupos.push(validos);
      };

      if (!endCliPartes.partes.length) {
        grupos.push([
          { rotulo: "Endereço do contratante", valor: cliente.endereco || "-" }
        ]);
        return grupos;
      }

      const ehApartamento = Boolean(condominio || numeroCondominio || torreObj || apartamento);

      if (ehApartamento) {
        pushGrupo([
          tipoLocal ? { rotulo: "Tipo do local do serviço", valor: tipoLocal } : null,
          logradouro ? { rotulo: "Logradouro", valor: logradouro } : null,
          numeroCondominio
            ? { rotulo: "Número do condomínio", valor: numeroCondominio }
            : (numero ? { rotulo: "Número", valor: numero } : null)
        ]);
        pushGrupo([
          condominio ? { rotulo: "Condomínio", valor: condominio } : null,
          torreObj ? { rotulo: torreObj.rotulo === "Bloco" ? "Bloco" : "Torre", valor: torreObj.valor } : null,
          apartamento ? { rotulo: "Apartamento", valor: apartamento } : null,
          complemento ? { rotulo: "Complemento", valor: complemento } : null
        ]);
      } else {
        pushGrupo([
          tipoLocal ? { rotulo: "Tipo do local do serviço", valor: tipoLocal } : null,
          logradouro ? { rotulo: "Logradouro", valor: logradouro } : null,
          numero ? { rotulo: "Número", valor: numero } : null,
          complemento ? { rotulo: "Complemento", valor: complemento } : null
        ]);
      }

      if (extras.length) {
        grupos.push(extras.map((p) => ({
          rotulo: p.rotulo || "Informação adicional",
          valor: p.valor
        })));
      }

      pushGrupo([
        bairro ? { rotulo: "Bairro", valor: bairro } : null,
        cidade ? { rotulo: "Cidade", valor: cidade } : null,
        estado ? { rotulo: "Estado", valor: estado } : null,
        cep ? { rotulo: "Código de Endereçamento Postal (CEP)", valor: cep } : null
      ]);

      return grupos;
    }

    // ================= GERAÇÃO DE CONTRATO EM PDF (AUTOMÁTICO: 01 OU 02 FOLHAS A4) =================
    function gerarPdfContrato(cliente, contrato, fotoPerfilDataUrl = null) {
      const jsPDFRef = window.jspdf?.jsPDF;
      if (!jsPDFRef) return null;

      const doc = new jsPDFRef({
        orientation: "p",
        unit: "mm",
        format: "a4",
        compress: true
      });

      const margemX = 12;
      const larguraUtil = 210 - (margemX * 2);
      const yLinhaRodape = 281.5;
      const limite1Folha = 265;
      let y = 16;

      const matchEmissao = String(contrato.texto || "").match(/^DATA DE EMISSÃO:\s*(.+)$/m);
      const dataEmissaoPdf = (matchEmissao && matchEmissao[1])
        ? matchEmissao[1].trim()
        : (contrato.aceitoEmTexto || formatarDataHoraPorExtenso(new Date().toISOString()));

      const ehParcelado = contrato.formaPagamento === "PIX_PARCELADO" || Number(contrato.numParcelas || 1) > 1;
      const totalParcelas = Number(contrato.numParcelas || 1);
      const totalParcelasFmt = padZeroNumero(totalParcelas);
      const cronograma = Array.isArray(contrato.cronograma) ? contrato.cronograma : [];
      const endClientePartes = obterPartesEnderecoDetalhado(cliente.endereco, cliente.enderecoDetalhes);

      const usarCorPdf = temaAtualConfig.sincronizarPdf !== false;
      const corDestaquePdf = usarCorPdf ? corParaPdfLegivel(temaAtualConfig.corDestaque, [2, 132, 199]) : [2, 132, 199];
      const corPrimariaPdf = usarCorPdf ? corParaPdfLegivel(temaAtualConfig.corPrimaria, [22, 163, 74]) : [22, 163, 74];
      const corPrimariaEscuraPdf = usarCorPdf ? corPrimariaPdf.map(c => Math.max(0, Math.round(c * 0.72))) : [22, 101, 52];

      const jurosPct = Number(contrato.jurosPercentual ?? (
        Number(contrato.valorOriginal || 0) > 0 && Number(contrato.juros || 0) > 0
          ? Math.round((Number(contrato.juros) / Number(contrato.valorOriginal)) * 100)
          : 0
      ));
      const jurosTexto = Number(contrato.juros || 0) > 0
        ? `${padZeroNumero(jurosPct)}% (${formatarRealSemNbsp(contrato.juros)})`
        : "R$ 0,00 (sem juros)";

      const condicaoPgtoTexto = descreverCondicaoParcelas(cronograma, totalParcelas, contrato.valorParcela);
      const chavePixContrato = String(contrato.chavePix || PIX_EMPRESA.chaveExibicao || "12991301885").trim();

      const gruposInlinePrestador = [
        [
          { rotulo: "Razão / Nome", valor: EMPRESA_INFO.responsavel, negritoValor: true, corValor: [15, 23, 42] },
          { rotulo: "Cadastro Nacional da Pessoa Jurídica (CNPJ)", valor: EMPRESA_INFO.cnpj }
        ],
        [
          { rotulo: "Logradouro", valor: EMPRESA_INFO.logradouro },
          { rotulo: "Número", valor: EMPRESA_INFO.numero },
          { rotulo: "Bairro", valor: EMPRESA_INFO.bairro },
          { rotulo: "Cidade", valor: EMPRESA_INFO.cidade },
          { rotulo: "Estado", valor: EMPRESA_INFO.estado }
        ],
        [
          { rotulo: "Código de Endereçamento Postal (CEP)", valor: EMPRESA_INFO.cep },
          { rotulo: "Chave Pix oficial", valor: chavePixContrato, negritoValor: true, corValor: corPrimariaEscuraPdf }
        ]
      ];

      const gruposInlineContratante = montarGruposInlineContratante(cliente, endClientePartes);

      const linhasResumo = [
        ...(contrato.descricaoServico ? [{
          rotulo: "Descrição do serviço",
          valor: contrato.descricaoServico,
          fill: [248, 250, 252],
          corValor: [15, 23, 42],
          negrito: true,
          deltaTam: 0
        }] : []),
        {
          rotulo: "Modalidade",
          valor: ehParcelado ? "Pix Parcelado" : "Pix à Vista (sem juros)",
          fill: [255, 255, 255],
          corValor: [30, 41, 59],
          negrito: false,
          deltaTam: 0
        },
        {
          rotulo: "Valor original",
          valor: formatarRealSemNbsp(contrato.valorOriginal),
          fill: [248, 250, 252],
          corValor: [30, 41, 59],
          negrito: false,
          deltaTam: 0
        },
        {
          rotulo: "Juros aplicados",
          valor: jurosTexto,
          fill: [255, 255, 255],
          corValor: [30, 41, 59],
          negrito: false,
          deltaTam: 0
        },
        {
          rotulo: "Valor total final",
          valor: formatarRealSemNbsp(contrato.total),
          fill: [236, 253, 245],
          corValor: corPrimariaEscuraPdf,
          negrito: true,
          deltaTam: 0.7
        },
        {
          rotulo: ehParcelado ? "Condição de pagamento" : "Forma de pagamento",
          valor: condicaoPgtoTexto,
          fill: [240, 249, 255],
          corValor: corDestaquePdf,
          negrito: true,
          deltaTam: 0.3
        }
      ];

      const paragrafosClausulas = extrairClausulasParaPdf(contrato.texto);

      const gruposInlineAceite = [
        [
          ...(cliente.idCliente ? [{ rotulo: "ID do cliente", valor: cliente.idCliente, negritoValor: true }] : []),
          { rotulo: "Contratante confirmado", valor: cliente.nome || "-" },
          { rotulo: "Cadastro de Pessoas Físicas (CPF)", valor: cliente.cpf || "-" }
        ],
        [
          { rotulo: "Prestador confirmado", valor: EMPRESA_INFO.responsavel },
          { rotulo: "Cadastro Nacional da Pessoa Jurídica (CNPJ)", valor: EMPRESA_INFO.cnpj }
        ],
        [
          {
            rotulo: "Local e data do aceite",
            valor: `${EMPRESA_INFO.cidadeEstado}, ${contrato.aceitoEmTexto || dataEmissaoPdf}`
          }
        ],
        [
          {
            rotulo: "Código de verificação (SHA-256)",
            valor: contrato.hashContrato || "-"
          }
        ],
        [
          {
            rotulo: "Dispositivo utilizado (identificação do navegador)",
            valor: contrato.dispositivo || "-"
          }
        ],
        [
          {
            rotulo: "Validação",
            valor: "Aceite eletrônico confirmado no aplicativo (dispensa assinatura manuscrita).",
            negritoValor: true,
            corRotulo: corPrimariaEscuraPdf,
            corValor: corPrimariaEscuraPdf
          }
        ]
      ];

      const desenharTituloSecaoAt = (titulo, x, yPos, largura, fSize = 9.8, espacoApos = 3.0) => {
        doc.setFont("helvetica", "bold");
        doc.setFontSize(fSize);
        doc.setTextColor(15, 23, 42);
        doc.text(sanitizarTextoPdf(titulo), x, yPos);
        doc.setDrawColor(203, 213, 225);
        doc.setLineWidth(0.32);
        doc.line(x, yPos + 1.6, x + largura, yPos + 1.6);
        return yPos + 1.6 + espacoApos;
      };

      const medirLargura = (texto, negrito, fSize) => {
        doc.setFont("helvetica", negrito ? "bold" : "normal");
        doc.setFontSize(fSize);
        return doc.getTextWidth(texto);
      };

      // Protegida contra rótulos longos e evita laços infinitos ao quebrar palavras longas
      const quebrarSegmentoLongo = (seg, fSize, maxLargura, espacoMm) => {
        const lbl = seg.rotulo ? `${sanitizarTextoPdf(seg.rotulo)}:` : "";
        const val = sanitizarTextoPdf(seg.valor || "-");
        const corRot = seg.corRotulo || [71, 85, 105];
        const corVal = seg.corValor || [15, 23, 42];
        const negVal = Boolean(seg.negritoValor);

        const largLbl = lbl ? medirLargura(lbl, true, fSize) : 0;
        const largLblComEsp = lbl ? (largLbl + espacoMm) : 0;
        const largVal = medirLargura(val, negVal, fSize);

        if (largLblComEsp + largVal <= maxLargura) {
          const itens = [];
          if (lbl) itens.push({ texto: lbl, negrito: true, cor: corRot, largura: largLbl, gapApos: espacoMm });
          itens.push({ texto: val, negrito: negVal, cor: corVal, largura: largVal, gapApos: 0 });
          return [itens];
        }

        if (lbl && !/\s/.test(val) && largVal <= maxLargura) {
          return [
            [{ texto: lbl, negrito: true, cor: corRot, largura: largLbl, gapApos: 0 }],
            [{ texto: val, negrito: negVal, cor: corVal, largura: largVal, gapApos: 0 }]
          ];
        }

        const linhas = [];
        const palavras = val.split(/\s+/).filter(Boolean);
        let idx = 0;
        let ehPrimeira = true;
        let seguranca = 0;

        while (idx < palavras.length && seguranca < 400) {
          seguranca += 1;
          const disp = ehPrimeira ? (maxLargura - largLblComEsp) : maxLargura;

          if (ehPrimeira && lbl && disp < 18 && medirLargura(palavras[idx], negVal, fSize) > disp) {
            linhas.push([{ texto: lbl, negrito: true, cor: corRot, largura: largLbl, gapApos: 0 }]);
            ehPrimeira = false;
            continue;
          }

          let trecho = "";
          while (idx < palavras.length) {
            const cand = trecho ? `${trecho} ${palavras[idx]}` : palavras[idx];
            if (medirLargura(cand, negVal, fSize) <= disp) {
              trecho = cand;
              idx += 1;
            } else {
              break;
            }
          }

          if (!trecho && idx < palavras.length) {
            doc.setFont("helvetica", negVal ? "bold" : "normal");
            doc.setFontSize(fSize);
            const pedacos = doc.splitTextToSize(palavras[idx], Math.max(12, disp));
            trecho = pedacos[0] || palavras[idx];
            if (pedacos.length > 1 && trecho.length > 0 && trecho.length < palavras[idx].length) {
              palavras[idx] = palavras[idx].slice(trecho.length);
            } else {
              idx += 1;
            }
          }

          const runs = [];
          if (ehPrimeira && lbl) {
            runs.push({ texto: lbl, negrito: true, cor: corRot, largura: largLbl, gapApos: trecho ? espacoMm : 0 });
          }
          if (trecho) {
            runs.push({ texto: trecho, negrito: negVal, cor: corVal, largura: medirLargura(trecho, negVal, fSize), gapApos: 0 });
          }
          linhas.push(runs);
          ehPrimeira = false;
        }

        return linhas.length ? linhas : [[{ texto: lbl || val, negrito: Boolean(lbl), cor: lbl ? corRot : corVal, largura: lbl ? largLbl : largVal, gapApos: 0 }]];
      };

      const medirCardInline = (grupos, larguraCard, cfg, comHeader = true) => {
        const padLeft = cfg.padLeft;
        const padRight = cfg.padRight;
        const maxLargura = larguraCard - 1.3 - padLeft - padRight;
        const fSize = cfg.fontSize;
        const espacoMm = 0.28 * fSize * 0.352778;
        const gapSepMm = 0.72 * fSize * 0.352778;
        const largBarra = medirLargura("|", false, fSize);
        const largSepTotal = gapSepMm + largBarra + gapSepMm;
        const cap = 0.254 * fSize;

        const linhasVisuais = [];

        grupos.forEach((grupo) => {
          let linhaAtual = [];
          let larguraAtual = 0;

          grupo.forEach((seg) => {
            const lbl = seg.rotulo ? `${sanitizarTextoPdf(seg.rotulo)}:` : "";
            const val = sanitizarTextoPdf(seg.valor || "-");
            const corRot = seg.corRotulo || [71, 85, 105];
            const corVal = seg.corValor || [15, 23, 42];
            const negVal = Boolean(seg.negritoValor);

            const largLbl = lbl ? medirLargura(lbl, true, fSize) : 0;
            const largLblComEsp = lbl ? (largLbl + espacoMm) : 0;
            const largVal = medirLargura(val, negVal, fSize);
            const largSeg = largLblComEsp + largVal;

            if (largSeg <= maxLargura) {
              const runsSeg = [];
              if (lbl) runsSeg.push({ texto: lbl, negrito: true, cor: corRot, largura: largLbl, gapApos: espacoMm });
              runsSeg.push({ texto: val, negrito: negVal, cor: corVal, largura: largVal, gapApos: 0 });

              if (!linhaAtual.length) {
                linhaAtual = runsSeg;
                larguraAtual = largSeg;
              } else if (larguraAtual + largSepTotal + largSeg <= maxLargura) {
                linhaAtual[linhaAtual.length - 1].gapApos = gapSepMm;
                linhaAtual.push({ texto: "|", negrito: false, cor: [148, 163, 184], largura: largBarra, gapApos: gapSepMm });
                linhaAtual.push(...runsSeg);
                larguraAtual += largSepTotal + largSeg;
              } else {
                linhasVisuais.push(linhaAtual);
                linhaAtual = runsSeg;
                larguraAtual = largSeg;
              }
            } else {
              if (linhaAtual.length) {
                linhasVisuais.push(linhaAtual);
                linhaAtual = [];
                larguraAtual = 0;
              }
              const quebradas = quebrarSegmentoLongo(seg, fSize, maxLargura, espacoMm);
              quebradas.forEach((lnRuns) => linhasVisuais.push(lnRuns));
            }
          });

          if (linhaAtual.length) {
            linhasVisuais.push(linhaAtual);
          }
        });

        const headerH = comHeader ? cfg.headerH : 0;
        const nLinhas = linhasVisuais.length;
        const corpoH = nLinhas > 0
          ? (cfg.padTop + cap + ((nLinhas - 1) * cfg.lineStep) + cfg.padBottom)
          : 0;

        return {
          linhasVisuais,
          headerH,
          corpoH,
          alturaTotal: headerH + corpoH,
          fSize,
          cap,
          padLeft,
          padTop: cfg.padTop,
          lineStep: cfg.lineStep
        };
      };

      const desenharCardInline = (layout, titulo, x, yPos, larguraCard, corFaixa, corTitulo, fundoCard, fundoHeader) => {
        doc.setFillColor(...fundoCard);
        doc.setDrawColor(203, 213, 225);
        doc.setLineWidth(0.28);
        doc.roundedRect(x, yPos, larguraCard, layout.alturaTotal, 1.8, 1.8, "FD");

        if (layout.headerH > 0 && titulo) {
          doc.setFillColor(...fundoHeader);
          doc.roundedRect(x + 0.14, yPos + 0.14, larguraCard - 0.28, layout.headerH, 1.6, 1.6, "F");
          doc.rect(x + 0.14, yPos + layout.headerH - 1.5, larguraCard - 0.28, 1.6, "F");

          doc.setDrawColor(226, 232, 240);
          doc.setLineWidth(0.2);
          doc.line(x + 0.2, yPos + layout.headerH, x + larguraCard - 0.2, yPos + layout.headerH);

          doc.setFont("helvetica", "bold");
          doc.setFontSize(Math.max(6.8, layout.fSize - 0.4));
          doc.setTextColor(...corTitulo);
          doc.text(sanitizarTextoPdf(titulo), x + layout.padLeft + 1.2, yPos + (layout.headerH / 2) + (0.254 * Math.max(6.8, layout.fSize - 0.4) / 2));
        }

        doc.setFillColor(...corFaixa);
        doc.rect(x, yPos + 1.4, 1.35, Math.max(2, layout.alturaTotal - 2.8), "F");

        const xInicioTexto = x + 1.35 + layout.padLeft;
        let baselineY = yPos + layout.headerH + layout.padTop + layout.cap;

        doc.setFontSize(layout.fSize);
        layout.linhasVisuais.forEach((runs) => {
          let cursorX = xInicioTexto;
          runs.forEach((run) => {
            doc.setFont("helvetica", run.negrito ? "bold" : "normal");
            doc.setTextColor(...run.cor);
            doc.text(run.texto, cursorX, baselineY);
            cursorX += run.largura + run.gapApos;
          });
          baselineY += layout.lineStep;
        });

        return yPos + layout.alturaTotal;
      };

      const quebrarLinhasClausula = (texto, fSize, maxLargura) => {
        doc.setFont("helvetica", "normal");
        doc.setFontSize(fSize);
        const linhas = doc.splitTextToSize(texto, maxLargura);
        if (linhas.length >= 2) {
          const ultima = String(linhas[linhas.length - 1] || "").trim();
          const palavrasUlt = ultima.split(/\s+/).filter(Boolean);
          if (ultima.length <= 24 && palavrasUlt.length <= 3) {
            const penultima = String(linhas[linhas.length - 2] || "").trim();
            const palavrasPen = penultima.split(/\s+/).filter(Boolean);
            if (palavrasPen.length >= 4) {
              const movida = palavrasPen.pop();
              const novaPen = palavrasPen.join(" ");
              const novaUlt = `${movida} ${ultima}`;
              if (doc.getTextWidth(novaUlt) <= maxLargura) {
                linhas[linhas.length - 2] = novaPen;
                linhas[linhas.length - 1] = novaUlt;
              }
            }
          }
        }
        return linhas;
      };

      const medirClausulas = (cfg) => {
        const cap = 0.254 * cfg.clausulaText;
        const maxLarg = larguraUtil - 0.5;
        let altura = 0;
        const itens = [];

        paragrafosClausulas.forEach((item) => {
          if (item.tipo === "blank") {
            altura += cfg.blankGap;
            itens.push({ tipo: "blank", h: cfg.blankGap });
            return;
          }
          if (item.tipo === "clausula") {
            doc.setFont("helvetica", "bold");
            doc.setFontSize(cfg.clausulaTitulo);
            const linhas = doc.splitTextToSize(item.texto, maxLarg);
            const h = cfg.clausulaTop + (linhas.length * cfg.clausulaTitleStep) + cfg.clausulaBottom;
            altura += h;
            itens.push({ tipo: "clausula", linhas, h });
            return;
          }
          const ehBullet = /^-\s/.test(item.texto);
          const recuo = ehBullet ? 3.0 : 0;
          const linhas = quebrarLinhasClausula(item.texto, cfg.clausulaText, maxLarg - recuo);
          const h = (linhas.length * cfg.clausulaStep) + cfg.paraGap;
          altura += h;
          itens.push({ tipo: "texto", linhas, recuo, h });
        });

        while (itens.length && itens[itens.length - 1].tipo === "blank") {
          altura -= itens.pop().h;
        }
        return { itens, altura, cap };
      };

      const calcularPlano1Folha = (cfg) => {
        const yAposTopo = 12 + cfg.headerH + cfg.gapTopo;
        const tit1H = 1.6 + cfg.secEspaco;

        const layPrest = medirCardInline(gruposInlinePrestador, larguraUtil, cfg.inlinePartes, true);
        const layCont = medirCardInline(gruposInlineContratante, larguraUtil, cfg.inlinePartes, true);
        const sec1H = tit1H + layPrest.alturaTotal + cfg.gapCardsPartes + layCont.alturaTotal;

        const sec2H = tit1H + (linhasResumo.length * cfg.resumoRowH);

        const parcRowsH = cronograma.length * cfg.parcRowH;
        const sec3H = cronograma.length > 0 ? (tit1H + cfg.parcHeaderH + parcRowsH) : 0;

        const medClau = medirClausulas(cfg);
        const sec4H = tit1H + medClau.altura;

        const layAceite = medirCardInline(gruposInlineAceite, larguraUtil, cfg.inlineAceite, false);
        const sec5H = tit1H + layAceite.alturaTotal;

        const totalY = yAposTopo
          + sec1H + cfg.secGap
          + sec2H + cfg.secGap
          + (sec3H > 0 ? (sec3H + cfg.secGap) : 0)
          + sec4H + cfg.secGap
          + sec5H;

        return {
          cfg,
          totalY,
          cabe: totalY <= limite1Folha,
          yAposTopo,
          layPrest,
          layCont,
          medClau,
          layAceite
        };
      };

      const perfis1Folha = [
        {
          headerH: 20.5, gapTopo: 4.5, secFont: 9.2, secEspaco: 2.3, secGap: 4.2, gapCardsPartes: 2.0,
          inlinePartes: { fontSize: 7.7, lineStep: 3.55, padTop: 1.9, padBottom: 1.9, padLeft: 2.6, padRight: 2.6, headerH: 4.8 },
          resumoRowH: 5.5, resumoFont: 7.8,
          parcHeaderH: 5.6, parcRowH: 5.1, parcFont: 7.7,
          clausulaTitulo: 8.1, clausulaTitleStep: 3.65, clausulaTop: 1.15, clausulaBottom: 0.45,
          clausulaText: 7.6, clausulaStep: 3.32, paraGap: 0.5, blankGap: 0.9,
          inlineAceite: { fontSize: 7.45, lineStep: 3.45, padTop: 2.0, padBottom: 2.0, padLeft: 2.6, padRight: 2.6, headerH: 0 }
        },
        {
          headerH: 19.5, gapTopo: 4.0, secFont: 8.9, secEspaco: 2.0, secGap: 3.7, gapCardsPartes: 1.8,
          inlinePartes: { fontSize: 7.4, lineStep: 3.35, padTop: 1.75, padBottom: 1.75, padLeft: 2.4, padRight: 2.4, headerH: 4.5 },
          resumoRowH: 5.15, resumoFont: 7.55,
          parcHeaderH: 5.3, parcRowH: 4.8, parcFont: 7.45,
          clausulaTitulo: 7.8, clausulaTitleStep: 3.45, clausulaTop: 0.95, clausulaBottom: 0.35,
          clausulaText: 7.3, clausulaStep: 3.12, paraGap: 0.4, blankGap: 0.75,
          inlineAceite: { fontSize: 7.2, lineStep: 3.25, padTop: 1.8, padBottom: 1.8, padLeft: 2.4, padRight: 2.4, headerH: 0 }
        },
        {
          headerH: 18.8, gapTopo: 3.6, secFont: 8.6, secEspaco: 1.85, secGap: 3.2, gapCardsPartes: 1.6,
          inlinePartes: { fontSize: 7.15, lineStep: 3.18, padTop: 1.6, padBottom: 1.6, padLeft: 2.3, padRight: 2.3, headerH: 4.3 },
          resumoRowH: 4.85, resumoFont: 7.35,
          parcHeaderH: 5.0, parcRowH: 4.55, parcFont: 7.25,
          clausulaTitulo: 7.55, clausulaTitleStep: 3.28, clausulaTop: 0.85, clausulaBottom: 0.3,
          clausulaText: 7.05, clausulaStep: 2.95, paraGap: 0.32, blankGap: 0.65,
          inlineAceite: { fontSize: 6.95, lineStep: 3.08, padTop: 1.65, padBottom: 1.65, padLeft: 2.3, padRight: 2.3, headerH: 0 }
        },
        {
          headerH: 18.2, gapTopo: 3.2, secFont: 8.4, secEspaco: 1.7, secGap: 2.8, gapCardsPartes: 1.45,
          inlinePartes: { fontSize: 6.9, lineStep: 3.02, padTop: 1.45, padBottom: 1.45, padLeft: 2.2, padRight: 2.2, headerH: 4.1 },
          resumoRowH: 4.6, resumoFont: 7.15,
          parcHeaderH: 4.75, parcRowH: 4.3, parcFont: 7.05,
          clausulaTitulo: 7.3, clausulaTitleStep: 3.12, clausulaTop: 0.72, clausulaBottom: 0.25,
          clausulaText: 6.85, clausulaStep: 2.82, paraGap: 0.26, blankGap: 0.52,
          inlineAceite: { fontSize: 6.75, lineStep: 2.92, padTop: 1.5, padBottom: 1.5, padLeft: 2.2, padRight: 2.2, headerH: 0 }
        }
      ];

      let plano1Folha = null;
      for (const p of perfis1Folha) {
        const res = calcularPlano1Folha(p);
        if (res.cabe) {
          plano1Folha = res;
          break;
        }
      }

      const desenharCabecalho = (alturaHeader) => {
        const compacto = alturaHeader < 21;
        doc.setFillColor(248, 250, 252);
        doc.setDrawColor(203, 213, 225);
        doc.setLineWidth(0.32);
        doc.roundedRect(margemX, 12, larguraUtil, alturaHeader, 2.2, 2.2, "FD");

        const fotoDiam = compacto ? Math.min(13.8, alturaHeader - 4.2) : 16;
        const fotoX = margemX + (compacto ? 3.0 : 3.5);
        const fotoY = 12 + (alturaHeader - fotoDiam) / 2;

        const desenharLogoFallback = () => {
          doc.setFillColor(240, 249, 255);
          doc.setDrawColor(202, 138, 4);
          doc.setLineWidth(0.5);
          doc.circle(fotoX + fotoDiam / 2, fotoY + fotoDiam / 2, fotoDiam / 2, "FD");
          doc.setFont("helvetica", "bold");
          doc.setFontSize(compacto ? 6.8 : 7.5);
          doc.setTextColor(15, 23, 42);
          doc.text("MMO", fotoX + fotoDiam / 2, fotoY + fotoDiam / 2 + 1.1, { align: "center" });
        };

        if (fotoPerfilDataUrl) {
          try {
            doc.addImage(fotoPerfilDataUrl, "JPEG", fotoX, fotoY, fotoDiam, fotoDiam, undefined, "FAST");
          } catch (e) {
            desenharLogoFallback();
          }
        } else {
          desenharLogoFallback();
        }

        const textoX = fotoX + fotoDiam + 4.0;
        const larguraTextoCab = (margemX + larguraUtil - 3.5) - textoX;
        const tituloPrincipal = ehParcelado
          ? "CONTRATO DE PRESTAÇÃO DE SERVIÇOS — PAGAMENTO PARCELADO"
          : "CONTRATO DE PRESTAÇÃO DE SERVIÇOS — PAGAMENTO À VISTA";

        doc.setFont("helvetica", "bold");
        doc.setFontSize(compacto ? 11.2 : 12.6);
        doc.setTextColor(15, 23, 42);
        doc.text("marcondes mão na obra", textoX, 12 + (compacto ? 5.9 : 6.9));

        doc.setFont("helvetica", "bold");
        doc.setFontSize(compacto ? 6.85 : 7.3);
        doc.setTextColor(...corDestaquePdf);
        doc.text(sanitizarTextoPdf(tituloPrincipal), textoX, 12 + (compacto ? 10.1 : 11.6), { maxWidth: larguraTextoCab });

        doc.setFont("helvetica", "normal");
        doc.setFontSize(compacto ? 6.45 : 7.1);
        doc.setTextColor(71, 85, 105);
        doc.text(
          sanitizarTextoPdf(`Ramo: ${EMPRESA_INFO.ramo}`),
          textoX,
          12 + (compacto ? 13.7 : 16.0),
          { maxWidth: larguraTextoCab }
        );
        doc.text(
          sanitizarTextoPdf(`Data de emissão: ${dataEmissaoPdf}`),
          textoX,
          12 + (compacto ? 16.8 : 19.6),
          { maxWidth: larguraTextoCab }
        );

        doc.setDrawColor(...corDestaquePdf);
        doc.setLineWidth(0.65);
        doc.line(margemX, 12 + alturaHeader + 1.5, margemX + larguraUtil, 12 + alturaHeader + 1.5);

        return 12 + alturaHeader + (compacto ? 3.5 : 6.0);
      };

      const desenharTabelaResumo = (rowH, fSize) => {
        const colRotuloW = 48;
        const cap = 0.254 * fSize;
        linhasResumo.forEach((ln) => {
          doc.setFillColor(...ln.fill);
          doc.setDrawColor(226, 232, 240);
          doc.setLineWidth(0.2);
          doc.rect(margemX, y, larguraUtil, rowH, "FD");

          const baselineY = y + (rowH / 2) + (cap / 2);

          doc.setFont("helvetica", "bold");
          doc.setFontSize(fSize);
          doc.setTextColor(71, 85, 105);
          doc.text(sanitizarTextoPdf(`${ln.rotulo}:`), margemX + 3.0, baselineY);

          const tamVal = fSize + Number(ln.deltaTam || 0);
          const baselineValY = y + (rowH / 2) + ((0.254 * tamVal) / 2);
          doc.setFont("helvetica", ln.negrito ? "bold" : "normal");
          doc.setFontSize(tamVal);
          doc.setTextColor(...ln.corValor);
          doc.text(sanitizarTextoPdf(ln.valor), margemX + colRotuloW, baselineValY, { maxWidth: larguraUtil - colRotuloW - 3.0 });

          y += rowH;
        });
      };

      const desenharTabelaParcelas = (headerH, rowH, fSize, permitirQuebra = false) => {
        const colParcW = 36;
        const colVencW = 68;
        const colValorW = 40;
        const colStatusW = larguraUtil - colParcW - colVencW - colValorW;

        const xParc = margemX + 3.0;
        const xVenc = margemX + colParcW + 2.0;
        const xValor = margemX + colParcW + colVencW + colValorW - 3.0;
        const xStatus = margemX + colParcW + colVencW + colValorW + (colStatusW / 2);

        const desenharCabParc = () => {
          doc.setFillColor(226, 232, 240);
          doc.setDrawColor(203, 213, 225);
          doc.setLineWidth(0.25);
          doc.rect(margemX, y, larguraUtil, headerH, "FD");

          doc.setFont("helvetica", "bold");
          doc.setFontSize(Math.max(6.9, fSize - 0.1));
          doc.setTextColor(30, 41, 59);
          const baseH = y + (headerH / 2) + ((0.254 * Math.max(6.9, fSize - 0.1)) / 2);
          doc.text("Parcela", xParc, baseH);
          doc.text("Vencimento", xVenc, baseH);
          doc.text("Valor", xValor, baseH, { align: "right" });
          doc.text("Situação", xStatus, baseH, { align: "center" });
          y += headerH;
        };

        desenharCabParc();

        const cap = 0.254 * fSize;
        cronograma.forEach((p, idx) => {
          if (permitirQuebra && y + rowH > 272) {
            doc.addPage();
            y = 16;
            desenharCabParc();
          }
          const fundo = idx % 2 === 0 ? [255, 255, 255] : [248, 250, 252];
          doc.setFillColor(...fundo);
          doc.setDrawColor(226, 232, 240);
          doc.setLineWidth(0.2);
          doc.rect(margemX, y, larguraUtil, rowH, "FD");

          const baseY = y + (rowH / 2) + (cap / 2);
          const numFmt = padZeroNumero(p.numero || (idx + 1));
          const parcLabel = totalParcelas === 1
            ? "Parcela única (01 de 01)"
            : `Parcela ${numFmt} de ${totalParcelasFmt}`;
          const vencTexto = `dia ${formatarDataBR(p.vencimento)} às ${normalizarHora(p.horaVencimento || "23:59")}`;
          const valorTexto = formatarRealSemNbsp(p.valor || contrato.valorParcela);
          const pago = p.pago === true || String(p.status || "").toUpperCase() === "PAGA";

          doc.setFont("helvetica", "bold");
          doc.setFontSize(fSize);
          doc.setTextColor(15, 23, 42);
          doc.text(sanitizarTextoPdf(parcLabel), xParc, baseY);

          doc.setFont("helvetica", "normal");
          doc.setTextColor(51, 65, 85);
          doc.text(sanitizarTextoPdf(vencTexto), xVenc, baseY);

          doc.setFont("helvetica", "bold");
          doc.setTextColor(15, 23, 42);
          doc.text(sanitizarTextoPdf(valorTexto), xValor, baseY, { align: "right" });

          doc.setFont("helvetica", "bold");
          doc.setFontSize(Math.max(6.8, fSize - 0.15));
          doc.setTextColor(...(pago ? [22, 101, 52] : [180, 83, 9]));
          doc.text(pago ? "Paga" : "Pendente", xStatus, baseY, { align: "center" });

          y += rowH;
        });
      };

      const desenharClausulas = (medClau, cfg, permitirQuebra = false) => {
        const cap = medClau.cap;
        medClau.itens.forEach((item) => {
          if (item.tipo === "blank") {
            if (!permitirQuebra || y < 270) {
              y += item.h;
            }
            return;
          }

          if (item.tipo === "clausula") {
            if (permitirQuebra && y + item.h + 8 > 272) {
              doc.addPage();
              y = 16;
            }
            y += cfg.clausulaTop;
            doc.setFont("helvetica", "bold");
            doc.setFontSize(cfg.clausulaTitulo);
            doc.setTextColor(15, 23, 42);
            item.linhas.forEach((ln) => {
              doc.text(ln, margemX, y + cap);
              y += cfg.clausulaTitleStep;
            });
            y += cfg.clausulaBottom;
            return;
          }

          if (permitirQuebra && y + item.h > 272) {
            doc.addPage();
            y = 16;
          }
          doc.setFont("helvetica", "normal");
          doc.setFontSize(cfg.clausulaText);
          doc.setTextColor(30, 41, 59);
          item.linhas.forEach((ln) => {
            doc.text(ln, margemX + item.recuo, y + cap);
            y += cfg.clausulaStep;
          });
          y += cfg.paraGap;
        });
      };

      const desenharSecao = (titulo, secFont, secEspaco) => {
        y = desenharTituloSecaoAt(titulo, margemX, y, larguraUtil, secFont, secEspaco);
      };

      if (plano1Folha) {
        const { cfg, layPrest, layCont, medClau, layAceite } = plano1Folha;
        y = desenharCabecalho(cfg.headerH) + (cfg.gapTopo - 3.5);

        desenharSecao("1. DADOS DAS PARTES", cfg.secFont, cfg.secEspaco);
        y = desenharCardInline(
          layPrest, "PRESTADOR DE SERVIÇOS", margemX, y, larguraUtil,
          corDestaquePdf, corDestaquePdf, [248, 250, 252], [240, 249, 255]
        );
        y += cfg.gapCardsPartes;
        y = desenharCardInline(
          layCont, "CONTRATANTE", margemX, y, larguraUtil,
          corPrimariaPdf, corPrimariaEscuraPdf, [248, 250, 252], [236, 253, 245]
        );
        y += cfg.secGap;

        desenharSecao("2. RESUMO FINANCEIRO DO ACORDO", cfg.secFont, cfg.secEspaco);
        desenharTabelaResumo(cfg.resumoRowH, cfg.resumoFont);
        y += cfg.secGap;

        let numSec = 3;
        if (cronograma.length > 0) {
          desenharSecao(`${numSec}. CRONOGRAMA DE VENCIMENTOS`, cfg.secFont, cfg.secEspaco);
          desenharTabelaParcelas(cfg.parcHeaderH, cfg.parcRowH, cfg.parcFont, false);
          y += cfg.secGap;
          numSec += 1;
        }

        desenharSecao(`${numSec}. CLÁUSULAS CONTRATUAIS`, cfg.secFont, cfg.secEspaco);
        desenharClausulas(medClau, cfg, false);
        y += cfg.secGap;
        numSec += 1;

        desenharSecao(`${numSec}. REGISTRO DE ACEITE ELETRÔNICO`, cfg.secFont, cfg.secEspaco);
        y = desenharCardInline(
          layAceite, "", margemX, y, larguraUtil,
          corPrimariaPdf, corPrimariaEscuraPdf, [236, 253, 245], [236, 253, 245]
        );
      } else {
        const cfg2 = {
          headerH: 22.5, secFont: 9.8, secEspaco: 3.0, secGap: 6.2, gapCardsPartes: 2.5,
          inlinePartes: { fontSize: 8.2, lineStep: 3.9, padTop: 2.2, padBottom: 2.2, padLeft: 3.0, padRight: 3.0, headerH: 5.3 },
          resumoRowH: 6.4, resumoFont: 8.4,
          parcHeaderH: 6.3, parcRowH: 6.0, parcFont: 8.1,
          clausulaTitulo: 8.8, clausulaTitleStep: 4.1, clausulaTop: 1.5, clausulaBottom: 0.7,
          clausulaText: 8.3, clausulaStep: 3.85, paraGap: 0.9, blankGap: 1.8,
          inlineAceite: { fontSize: 7.9, lineStep: 3.8, padTop: 2.4, padBottom: 2.4, padLeft: 3.0, padRight: 3.0, headerH: 0 }
        };

        y = desenharCabecalho(cfg2.headerH);

        desenharSecao("1. DADOS DAS PARTES", cfg2.secFont, cfg2.secEspaco);
        const layPrest2 = medirCardInline(gruposInlinePrestador, larguraUtil, cfg2.inlinePartes, true);
        y = desenharCardInline(
          layPrest2, "PRESTADOR DE SERVIÇOS", margemX, y, larguraUtil,
          corDestaquePdf, corDestaquePdf, [248, 250, 252], [240, 249, 255]
        );
        y += cfg2.gapCardsPartes;

        const layCont2 = medirCardInline(gruposInlineContratante, larguraUtil, cfg2.inlinePartes, true);
        y = desenharCardInline(
          layCont2, "CONTRATANTE", margemX, y, larguraUtil,
          corPrimariaPdf, corPrimariaEscuraPdf, [248, 250, 252], [236, 253, 245]
        );
        y += cfg2.secGap;

        desenharSecao("2. RESUMO FINANCEIRO DO ACORDO", cfg2.secFont, cfg2.secEspaco);
        desenharTabelaResumo(cfg2.resumoRowH, cfg2.resumoFont);
        y += cfg2.secGap;

        let numSec2 = 3;
        if (cronograma.length > 0) {
          desenharSecao(`${numSec2}. CRONOGRAMA DE VENCIMENTOS`, cfg2.secFont, cfg2.secEspaco);
          desenharTabelaParcelas(cfg2.parcHeaderH, cfg2.parcRowH, cfg2.parcFont, true);
          y += cfg2.secGap;
          numSec2 += 1;
        }

        const medClau2 = medirClausulas(cfg2);
        const layAceite2 = medirCardInline(gruposInlineAceite, larguraUtil, cfg2.inlineAceite, false);

        if (y > 235) {
          doc.addPage();
          y = 16;
        }
        desenharSecao(`${numSec2}. CLÁUSULAS CONTRATUAIS`, cfg2.secFont, cfg2.secEspaco);
        desenharClausulas(medClau2, cfg2, true);
        y += cfg2.secGap;
        numSec2 += 1;

        if (y + 10 + layAceite2.alturaTotal > 272) {
          doc.addPage();
          y = 16;
        }
        desenharSecao(`${numSec2}. REGISTRO DE ACEITE ELETRÔNICO`, cfg2.secFont, cfg2.secEspaco);
        y = desenharCardInline(
          layAceite2, "", margemX, y, larguraUtil,
          corPrimariaPdf, corPrimariaEscuraPdf, [236, 253, 245], [236, 253, 245]
        );
      }

      const totalPaginas = doc.getNumberOfPages();
      const totalPaginasFmt = padZeroNumero(totalPaginas);
      for (let pg = 1; pg <= totalPaginas; pg++) {
        doc.setPage(pg);
        doc.setDrawColor(226, 232, 240);
        doc.setLineWidth(0.25);
        doc.line(margemX, yLinhaRodape, margemX + larguraUtil, yLinhaRodape);

        doc.setFont("helvetica", "normal");
        doc.setFontSize(7.1);
        doc.setTextColor(100, 116, 139);
        doc.text(
          sanitizarTextoPdf(`marcondes mão na obra — Cadastro Nacional da Pessoa Jurídica (CNPJ): ${EMPRESA_INFO.cnpj} — Emitido eletronicamente`),
          margemX,
          yLinhaRodape + 4.3
        );
        doc.text(`Página ${padZeroNumero(pg)} de ${totalPaginasFmt}`, margemX + larguraUtil, yLinhaRodape + 4.3, { align: "right" });
      }

      const nomeArquivo = `contrato_${ehParcelado ? "parcelado" : "avista"}_${slugArquivo(cliente.nome)}.pdf`;
      const blob = doc.output("blob");
      return { blob, nomeArquivo, paginas: totalPaginas };
    }

    function blobParaDataUrl(blob) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(String(reader.result || ""));
        reader.onerror = () => reject(new Error("Não foi possível preparar o arquivo PDF para envio."));
        reader.readAsDataURL(blob);
      });
    }

    async function enviarContratoParaPlanilha(cliente, contrato, fotoPerfilDataUrl = null) {
      let fotoFinal = fotoPerfilDataUrl;
      if (!fotoFinal) {
        try {
          fotoFinal = await carregarFotoPerfilDataUrl();
        } catch (e) {}
      }

      const pdfInfo = gerarPdfContrato(cliente, contrato, fotoFinal);
      if (!pdfInfo || !pdfInfo.blob) {
        throw new Error("Não foi possível gerar o PDF do contrato no navegador.");
      }

      const dataUrl = await blobParaDataUrl(pdfInfo.blob);
      const base64Limpo = dataUrl.includes(",") ? dataUrl.split(",")[1] : dataUrl;
      if (!base64Limpo || base64Limpo.length > LIMITE_MAX_BASE64_CHARS) {
        throw new Error("O PDF do contrato excedeu o limite permitido para envio.");
      }

      const ehParcelado = contrato.formaPagamento === "PIX_PARCELADO" || Number(contrato.numParcelas || 1) > 1;
      const enderecoDetalhadoTexto = formatarEnderecoSemQuebra(cliente.endereco, cliente.enderecoDetalhes);

      const payload = {
        acao: "enviar_contrato",
        enviadoEmISO: new Date().toISOString(),
        origem: ehParcelado ? "CONTRATO_PARCELADO" : "CONTRATO_AVISTA",
        cliente: {
          idCliente: cliente.idCliente || "",
          nome: cliente.nome || "",
          cpf: cliente.cpf || "",
          telefone: cliente.telefone || "",
          email: cliente.email || "",
          endereco: enderecoDetalhadoTexto,
          enderecoDetalhes: cliente.enderecoDetalhes || null,
          pasta: cliente.pasta || ""
        },
        contrato: {
          idContrato: contrato.idContrato || "",
          tipo: ehParcelado ? "PARCELADO" : "AVISTA",
          formaPagamento: contrato.formaPagamento || (ehParcelado ? "PIX_PARCELADO" : "PIX_AVISTA"),
          descricao: contrato.descricao || (ehParcelado ? "Pagamento Parcelado" : "Pagamento à Vista"),
          descricaoServico: contrato.descricaoServico || "",
          valorOriginal: Number(contrato.valorOriginal || 0),
          juros: Number(contrato.juros || 0),
          jurosPercentual: Number(contrato.jurosPercentual || 0),
          total: Number(contrato.total || 0),
          numParcelas: Number(contrato.numParcelas || 1),
          valorParcela: Number(contrato.valorParcela || 0),
          dataPrimeiraParcela: contrato.dataPrimeiraParcela || "",
          horaVencimento: normalizarHora(contrato.horaVencimento || "23:59"),
          chavePix: contrato.chavePix || PIX_EMPRESA.chaveExibicao,
          aceitoEmTexto: contrato.aceitoEmTexto || "",
          hashContrato: contrato.hashContrato || "",
          dispositivo: contrato.dispositivo || "",
          cronograma: (Array.isArray(contrato.cronograma) ? contrato.cronograma : []).map((p) => ({
            numero: p.numero,
            vencimento: p.vencimento,
            horaVencimento: normalizarHora(p.horaVencimento || "23:59"),
            valor: Number(p.valor || 0),
            valorFormatado: p.valorFormatado || formatarRealSemNbsp(p.valor || 0),
            textoExtenso: naoQuebrarDataHoraTexto(p.textoExtenso || `dia ${formatarDataBR(p.vencimento)} às ${normalizarHora(p.horaVencimento || "23:59")}`)
          }))
        },
        arquivo: {
          nome: pdfInfo.nomeArquivo,
          mimeType: "application/pdf",
          tamanhoBytes: pdfInfo.blob.size,
          paginas: pdfInfo.paginas,
          base64: base64Limpo
        }
      };

      const resp = await fetchComTimeout(URL_PLANILHA_COMPROVANTE, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(payload)
      }, 65000);

      let respostaJson = null;
      const textoResp = await resp.text();
      try {
        respostaJson = JSON.parse(textoResp);
      } catch (e) {}

      // Garante erro real caso o Google devolva página HTML de login/permissão em vez de JSON
      if (!resp.ok || !respostaJson || respostaJson.ok === false) {
        throw new Error(respostaJson?.erro || "A planilha não retornou confirmação válida. Verifique se o script está implantado para 'Qualquer pessoa'.");
      }

      // Lê corretamente statusEmailEmpresa e statusEmailCliente devolvidos pelo Apps Script
      const statusEmp = respostaJson.statusEmailEmpresa;
      const statusCli = respostaJson.statusEmailCliente;
      const temStatusDetalhado = typeof statusEmp === "string" || typeof statusCli === "string";

      if (temStatusDetalhado) {
        const empOk = statusEmp === "Enviado";
        const cliOk = statusCli === "Enviado";
        if (!empOk || !cliOk) {
          const falhas = [];
          if (!empOk) falhas.push(`Empresa: ${statusEmp || "não informado"}`);
          if (!cliOk) falhas.push(`Cliente: ${statusCli || "não informado"}`);
          return {
            ok: true,
            emailEnviado: false,
            aviso: `Contrato salvo no Drive e na planilha, mas houve falha no envio de e-mail (${falhas.join(" | ")}).`,
            nomeArquivo: pdfInfo.nomeArquivo
          };
        }
      } else if (respostaJson.emailEnviado === false) {
        return {
          ok: true,
          emailEnviado: false,
          aviso: respostaJson.erroEmail || "Contrato salvo na planilha, mas houve falha ao disparar o e-mail.",
          nomeArquivo: pdfInfo.nomeArquivo
        };
      }

      return {
        ok: true,
        emailEnviado: true,
        nomeArquivo: pdfInfo.nomeArquivo,
        destinatarios: respostaJson?.destinatarios || `${cliente.email}, empresa`
      };
    }

    function atualizarCardStatusEmailContrato(elId, btnReenviarId, status, emailCliente) {
      const box = document.getElementById(elId);
      const btnReenviar = document.getElementById(btnReenviarId);
      if (!box) return;

      box.classList.remove("hidden");

      if (status.estado === "enviando") {
        box.className = "rounded-xl border border-sky-500/40 bg-sky-950/25 p-3.5 text-xs sm:text-sm leading-relaxed text-sky-200";
        box.innerHTML = `<strong>📤 Enviando contrato em PDF...</strong><br /><span class="text-slate-300">Aguarde um instante enquanto enviamos para <strong>${escHtml(emailCliente)}</strong> e para a empresa.</span>`;
        if (btnReenviar) btnReenviar.classList.add("hidden");
        return;
      }

      if (status.estado === "ok") {
        box.className = "rounded-xl border border-emerald-500/50 bg-emerald-950/30 p-3.5 text-xs sm:text-sm leading-relaxed text-emerald-200";
        box.innerHTML = `<strong>✅ Contrato em PDF enviado por e-mail!</strong><br /><span class="text-slate-200">Cópia entregue para <strong>${escHtml(emailCliente)}</strong> e para a empresa. Verifique também a caixa de Spam ou Lixo Eletrônico.</span>`;
        if (btnReenviar) btnReenviar.classList.add("hidden");
        return;
      }

      box.className = "rounded-xl border border-amber-500/50 bg-amber-950/25 p-3.5 text-xs sm:text-sm leading-relaxed text-amber-200";
      box.innerHTML = `<strong>⚠️ Contrato salvo na nuvem, mas o e-mail falhou</strong><br /><span class="text-slate-200">${escHtml(status.mensagem || "Não foi possível enviar o e-mail agora.")} Você pode baixar o PDF abaixo ou tocar em reenviar.</span>`;
      if (btnReenviar) btnReenviar.classList.remove("hidden");
    }

    async function dispararEnvioContratoEmSegundoPlano(cliente, contrato, contextoTela) {
      const cardId = contextoTela === "PARCELADO" ? "statusEmailParcelamento" : "pixStatusContratoEmail";
      const btnId = contextoTela === "PARCELADO" ? "btnReenviarContratoConfirmado" : "btnPixReenviarContrato";

      atualizarCardStatusEmailContrato(cardId, btnId, { estado: "enviando" }, cliente.email);

      try {
        const res = await enviarContratoParaPlanilha(cliente, contrato);
        if (res.emailEnviado) {
          if (ultimoContratoSessao && ultimoContratoSessao.contrato.idContrato === contrato.idContrato) {
            ultimoContratoSessao.emailStatus = "ok";
            ultimoContratoSessao.emailMensagem = "";
          }
          atualizarCardStatusEmailContrato(cardId, btnId, { estado: "ok" }, cliente.email);
          mostrarToast("Contrato em PDF enviado para seu e-mail e para a empresa!", "sucesso");
        } else {
          if (ultimoContratoSessao && ultimoContratoSessao.contrato.idContrato === contrato.idContrato) {
            ultimoContratoSessao.emailStatus = "erro";
            ultimoContratoSessao.emailMensagem = res.aviso;
          }
          atualizarCardStatusEmailContrato(cardId, btnId, { estado: "erro", mensagem: res.aviso }, cliente.email);
        }
      } catch (err) {
        const msg = err?.message || "Erro ao enviar contrato por e-mail.";
        if (ultimoContratoSessao && ultimoContratoSessao.contrato.idContrato === contrato.idContrato) {
          ultimoContratoSessao.emailStatus = "erro";
          ultimoContratoSessao.emailMensagem = msg;
        }
        atualizarCardStatusEmailContrato(cardId, btnId, { estado: "erro", mensagem: msg }, cliente.email);
      }
    }

    window.baixarContratoAtualPdf = async () => {
      if (!ultimoContratoSessao) {
        mostrarToast("Nenhum contrato recente disponível para download.", "aviso");
        return;
      }
      try {
        const fotoPerfilDataUrl = await carregarFotoPerfilDataUrl();
        const pdfInfo = gerarPdfContrato(ultimoContratoSessao.cliente, ultimoContratoSessao.contrato, fotoPerfilDataUrl);
        if (!pdfInfo || !pdfInfo.blob) {
          mostrarToast("Não foi possível gerar o PDF neste navegador.", "erro");
          return;
        }
        if (baixarBlobNoNavegador(pdfInfo.blob, pdfInfo.nomeArquivo)) {
          mostrarToast("Contrato em PDF baixado!", "sucesso");
        } else {
          mostrarToast("Falha ao iniciar o download do PDF.", "erro");
        }
      } catch (e) {
        mostrarToast("Erro ao gerar o PDF do contrato: " + (e?.message || "tente novamente."), "erro");
      }
    };

    window.reenviarContratoAtualPorEmail = async () => {
      if (!ultimoContratoSessao) return;
      const contextoAtual = telaAtual === "telaPix"
        ? "AVISTA"
        : (ultimoContratoSessao.contrato.formaPagamento === "PIX_PARCELADO" ? "PARCELADO" : "AVISTA");
      await dispararEnvioContratoEmSegundoPlano(
        ultimoContratoSessao.cliente,
        ultimoContratoSessao.contrato,
        contextoAtual
      );
    };

    // ================= COMPARTILHAMENTO NO WHATSAPP =================
    function abrirWhatsAppCompartilhar(texto) {
      const url = `https://wa.me/?text=${encodeURIComponent(String(texto || ""))}`;
      window.open(url, "_blank", "noopener,noreferrer");
    }

    window.compartilharContratoAtual = () => {
      if (!ultimoContratoSessao) {
        mostrarToast("Nenhum contrato recente para compartilhar.", "aviso");
        return;
      }
      const { cliente, contrato } = ultimoContratoSessao;
      const ehParc = contrato.formaPagamento === "PIX_PARCELADO" || Number(contrato.numParcelas || 1) > 1;
      const descTxt = contrato.descricaoServico ? `\nServiço: ${contrato.descricaoServico}` : "";
      const linhasParc = (Array.isArray(contrato.cronograma) ? contrato.cronograma : [])
        .map(p => `- Parcela ${padZeroNumero(p.numero)}: ${p.valorFormatado || formatarRealSemNbsp(p.valor)} (até dia ${formatarDataBR(p.vencimento)} às ${normalizarHora(p.horaVencimento || "23:59")})`)
        .join("\n");

      const msg = [
        `*marcondes mão na obra — Resumo do Contrato*`,
        cliente.idCliente ? `ID do cliente: ${cliente.idCliente}` : "",
        `Cliente: ${cliente.nome}`,
        `Modalidade: ${ehParc ? `Pix Parcelado (${padZeroNumero(contrato.numParcelas)} parcelas)` : "Pix à Vista"}${descTxt}`,
        `Valor total: ${formatarRealSemNbsp(contrato.total)}`,
        linhasParc ? `\nVencimentos:\n${linhasParc}` : "",
        `\nChave Pix oficial: ${contrato.chavePix || PIX_EMPRESA.chaveExibicao}`,
        `Emitido em: ${contrato.aceitoEmTexto || formatarDataHoraPorExtenso(new Date().toISOString())}`
      ].filter(Boolean).join("\n");

      abrirWhatsAppCompartilhar(msg);
    };

    window.compartilharPixAtual = () => {
      const ctx = contextoPixAtual;
      const valorTxt = ctx && ctx.valor > 0 ? formatarRealSemNbsp(ctx.valor) : "conforme acordo";
      const vencTxt = ctx && ctx.vencimentoTexto ? `\nVencimento: ${ctx.vencimentoTexto}` : "";
      const msg = [
        `*marcondes mão na obra — Pagamento via Pix*`,
        `Chave Pix oficial: ${PIX_EMPRESA.chaveExibicao}`,
        `Valor: ${valorTxt}${vencTxt}`,
        payloadPixAtual ? `\nCódigo Pix Copia e Cola:\n${payloadPixAtual}` : ""
      ].filter(Boolean).join("\n");

      abrirWhatsAppCompartilhar(msg);
    };

    // ================= GERAÇÃO DE QR CODE PIX REAL (BR CODE EMV + CRC16) =================
    function normalizarTextoEmv(texto, limite) {
      return String(texto || "")
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .replace(/[^A-Za-z0-9 \-]/g, " ")
        .replace(/\s+/g, " ")
        .trim()
        .toUpperCase()
        .slice(0, limite);
    }

    function emvField(id, valor) {
      const v = String(valor ?? "");
      return `${id}${String(v.length).padStart(2, "0")}${v}`;
    }

    function crc16CCITT(str) {
      let crc = 0xffff;
      for (let i = 0; i < str.length; i++) {
        crc ^= str.charCodeAt(i) << 8;
        for (let j = 0; j < 8; j++) {
          crc = (crc & 0x8000) ? ((crc << 1) ^ 0x1021) : (crc << 1);
          crc &= 0xffff;
        }
      }
      return crc.toString(16).toUpperCase().padStart(4, "0");
    }

    function montarPayloadPix({ valor = 0, txid = "MMOPAG" } = {}) {
      const chave = String(PIX_EMPRESA.chaveBrCode || formatarChavePixParaBrCode(PIX_EMPRESA.chaveExibicao)).trim();
      const nome = normalizarTextoEmv(PIX_EMPRESA.nomeRecebedor, 25);
      const cidade = normalizarTextoEmv(PIX_EMPRESA.cidadeRecebedor, 15);
      const txidLimpo = String(txid || "MMOPAG")
        .replace(/[^A-Za-z0-9]/g, "")
        .toUpperCase()
        .slice(0, 25) || "***";

      const gui = emvField("00", "br.gov.bcb.pix");
      const key = emvField("01", chave);
      const merchantAccountInfo = emvField("26", `${gui}${key}`);

      const valorNum = Number(valor || 0);
      const fieldValor = valorNum > 0 ? emvField("54", valorNum.toFixed(2)) : "";
      const additionalData = emvField("62", emvField("05", txidLimpo));

      const semCrc = [
        emvField("00", "01"),
        emvField("01", valorNum > 0 ? "12" : "11"),
        merchantAccountInfo,
        emvField("52", "0000"),
        emvField("53", "986"),
        fieldValor,
        emvField("58", "BR"),
        emvField("59", nome),
        emvField("60", cidade),
        additionalData,
        "6304"
      ].join("");

      return `${semCrc}${crc16CCITT(semCrc)}`;
    }

    // ================= CONTROLE DE TELAS E BARRA INFERIOR =================
    function atualizarBarraInferior() {
      const btnVoltar = document.getElementById("btnBarraVoltar");
      const btnPix = document.getElementById("btnBarraPix");

      alternarVisibilidadeFlex(btnVoltar, telaAtual !== "telaMenu");
      alternarVisibilidadeFlex(btnPix, telaAtual !== "telaPix");
    }

    function mostrarTela(id) {
      document.querySelectorAll(".tela").forEach(el => el.classList.add("hidden"));
      const alvo = document.getElementById(id);
      if (alvo) alvo.classList.remove("hidden");
      telaAtual = id;
      atualizarBarraInferior();
      rolarParaTopo();
    }

    // ================= BUSCA AUTOMÁTICA DE CLIENTE NA NUVEM =================
    async function buscarClienteNoBanco(emailDigitado) {
      const email = String(emailDigitado || "").trim().toLowerCase();
      if (!email) return null;

      const idxKey = chaveEmail(email);
      try {
        const snapIdx = await get(ref(db, `${INDICE_EMAIL}/${idxKey}`));
        if (snapIdx.exists() && snapIdx.val()) {
          const reg = snapIdx.val();
          const pasta = reg.pasta;
          if (pasta) {
            const snapCli = await get(ref(db, `${RAIZ}/${pasta}`));
            if (snapCli.exists() && snapCli.val()?.cadastro) {
              const cad = snapCli.val().cadastro;
              return {
                ...cad,
                pasta,
                idCliente: normalizarIdCliente(cad.idCliente || reg.idCliente || "")
              };
            }
            const snapPre = await get(ref(db, `${PRE_CADASTROS}/${pasta}`));
            if (snapPre.exists() && snapPre.val()?.cadastro) {
              const cad = snapPre.val().cadastro;
              return {
                ...cad,
                pasta,
                idCliente: normalizarIdCliente(cad.idCliente || reg.idCliente || "")
              };
            }
          }
        }
      } catch (e) {}

      // Fallback para cadastros legados sem índice (protegido contra restrições de leitura na raiz)
      try {
        const [snapClientes, snapPreAll] = await Promise.all([
          get(ref(db, RAIZ)),
          get(ref(db, PRE_CADASTROS))
        ]);

        if (snapClientes.exists()) {
          const todos = snapClientes.val();
          for (const pasta of Object.keys(todos)) {
            const cad = todos[pasta]?.cadastro;
            if (cad && String(cad.email || "").trim().toLowerCase() === email) {
              return {
                ...cad,
                pasta,
                idCliente: normalizarIdCliente(cad.idCliente || "")
              };
            }
          }
        }

        if (snapPreAll.exists()) {
          const todosPre = snapPreAll.val();
          for (const pasta of Object.keys(todosPre)) {
            const cad = todosPre[pasta]?.cadastro;
            if (cad && String(cad.email || "").trim().toLowerCase() === email) {
              return {
                ...cad,
                pasta,
                idCliente: normalizarIdCliente(cad.idCliente || "")
              };
            }
          }
        }
      } catch (e) {}

      return null;
    }

    async function buscarContratosNaNuvemPorEmail(emailDigitado) {
      const email = String(emailDigitado || "").trim().toLowerCase();
      if (!email) return [];

      const encontrados = [];
      const seen = new Set();

      const adicionarPasta = (pasta, dadosCliente) => {
        if (!dadosCliente || !pasta) return;
        const cad = dadosCliente.cadastro || {};
        const contratosObj = dadosCliente.contratos || {};

        if (Object.keys(contratosObj).length === 0) {
          if (dadosCliente.historico || dadosCliente.contrato) {
            const key = `${pasta}::LEGACY`;
            if (!seen.has(key)) {
              seen.add(key);
              encontrados.push({
                pasta,
                idContrato: "LEGACY",
                ehLegado: true,
                cadastro: { ...cad, pasta },
                historico: dadosCliente.historico || {},
                contrato: dadosCliente.contrato || {}
              });
            }
          }
          return;
        }

        Object.keys(contratosObj).forEach(idContrato => {
          const cNode = contratosObj[idContrato];
          const key = `${pasta}::${idContrato}`;
          if (!seen.has(key) && cNode) {
            seen.add(key);
            encontrados.push({
              pasta,
              idContrato,
              ehLegado: false,
              cadastro: { ...cad, pasta },
              historico: cNode.historico || {},
              contrato: cNode.contrato || {}
            });
          }
        });
      };

      const idxKey = chaveEmail(email);
      try {
        const snapIdx = await get(ref(db, `${INDICE_EMAIL}/${idxKey}`));
        if (snapIdx.exists() && snapIdx.val()?.pasta) {
          const pastaIdx = snapIdx.val().pasta;
          const snapCli = await get(ref(db, `${RAIZ}/${pastaIdx}`));
          if (snapCli.exists()) adicionarPasta(pastaIdx, snapCli.val());
        }
      } catch (e) {}

      try {
        const snapClientes = await get(ref(db, RAIZ));
        if (snapClientes.exists()) {
          const todos = snapClientes.val();
          Object.keys(todos).forEach(pasta => {
            const d = todos[pasta];
            if (String(d?.cadastro?.email || "").trim().toLowerCase() === email) {
              adicionarPasta(pasta, d);
            }
          });
        }
      } catch (e) {}

      encontrados.sort((a, b) => {
        const dA = new Date(a.contrato?.aceitoEm || a.historico?.criadoEm || 0).getTime();
        const dB = new Date(b.contrato?.aceitoEm || b.historico?.criadoEm || 0).getTime();
        return dB - dA;
      });

      return encontrados;
    }

    async function verificarEmailDuplicadoNoBanco(email, pastaIgnorar = "") {
      const idxKey = chaveEmail(email);
      const snapIdx = await get(ref(db, `${EMAILS_INDEX}/${idxKey}`));
      if (snapIdx.exists()) {
        const val = snapIdx.val();
        if (val && typeof val === "object" && val.pasta) {
          if (pastaIgnorar && val.pasta === pastaIgnorar) return false;
          return true;
        }
        return !pastaIgnorar;
      }

      const snapPorEmail = await get(ref(db, `${INDICE_EMAIL}/${idxKey}`));
      if (snapPorEmail.exists() && snapPorEmail.val()?.pasta) {
        if (pastaIgnorar && snapPorEmail.val().pasta === pastaIgnorar) return false;
        return true;
      }

      return false;
    }

    // ================= SALVAR / CARREGAR ÚLTIMO CLIENTE NO APARELHO =================
    const ULTIMO_CLIENTE_KEY = "mmo_ultimo_cliente_v1";

    function salvarUltimoClienteLocal(cliente) {
      try {
        if (!cliente || !cliente.email) return;
        const resumo = {
          idCliente: normalizarIdCliente(cliente.idCliente || ""),
          nome: String(cliente.nome || "").trim(),
          email: String(cliente.email || "").trim().toLowerCase(),
          cpf: String(cliente.cpf || "").trim(),
          telefone: String(cliente.telefone || "").trim(),
          pasta: String(cliente.pasta || "").trim()
        };
        localStorage.setItem(ULTIMO_CLIENTE_KEY, JSON.stringify(resumo));
      } catch (e) {}
    }

    function obterUltimoClienteLocal() {
      try {
        const raw = localStorage.getItem(ULTIMO_CLIENTE_KEY);
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        if (!parsed || !parsed.email || !validarEmail(parsed.email)) return null;
        return parsed;
      } catch (e) {
        return null;
      }
    }

    function atualizarAtalhoUltimoCliente(wrapId, nomeId, emailId) {
      const wrap = document.getElementById(wrapId);
      const nomeEl = document.getElementById(nomeId);
      const emailEl = document.getElementById(emailId);
      if (!wrap || !nomeEl || !emailEl) return;

      const ultimo = obterUltimoClienteLocal();
      if (!ultimo) {
        alternarVisibilidadeFlex(wrap, false);
        return;
      }

      const tagId = ultimo.idCliente ? `[ID ${ultimo.idCliente}] ` : "";
      nomeEl.textContent = `${tagId}${ultimo.nome || "Cliente cadastrado"}`;
      emailEl.textContent = ultimo.email;
      alternarVisibilidadeFlex(wrap, true);
    }

    window.limparUltimoClienteAtivo = () => {
      try {
        localStorage.removeItem(ULTIMO_CLIENTE_KEY);
      } catch (e) {}
      atualizarAtalhoUltimoCliente("pagAtalhoUltimoCliente", "pagUltimoNome", "pagUltimoEmail");
      atualizarAtalhoUltimoCliente("conAtalhoUltimoCliente", "conUltimoNome", "conUltimoEmail");
      atualizarAtalhoUltimoCliente("compAtalhoUltimoCliente", "compUltimoNome", "compUltimoEmail");
      mostrarToast("Identificação removida deste aparelho.", "info");
    };

    window.continuarComUltimoClientePag = async () => {
      const ultimo = obterUltimoClienteLocal();
      if (!ultimo) return;
      document.getElementById("buscaEmailPag").value = ultimo.email;
      await verificarEmailPag();
    };

    window.continuarComUltimoClienteContrato = async () => {
      const ultimo = obterUltimoClienteLocal();
      if (!ultimo) return;
      document.getElementById("buscaEmailContrato").value = ultimo.email;
      await buscarContratosPorEmail();
    };

    window.continuarComUltimoClienteComprovante = async () => {
      const ultimo = obterUltimoClienteLocal();
      if (!ultimo) return;
      document.getElementById("compEmailBusca").value = ultimo.email;
      await verificarEmailComprovante();
    };

    // ================= TELA 01: NAVEGAÇÃO =================
    window.voltarMenu = () => {
      retornoAntesPix = null;
      mostrarTela("telaMenu");
    };

    window.voltar = () => {
      if (telaAtual === "telaPix") {
        if (retornoAntesPix === "TELA_CONTRATO_PARCELAS") {
          retornoAntesPix = null;
          mostrarTela("telaContrato");
          mostrarPassoContrato("PARCELAS");
          return;
        }
        if (retornoAntesPix === "TELA_CONTRATO_CONFIRMADO") {
          retornoAntesPix = null;
          mostrarTela("telaContratoConfirmado");
          return;
        }
        retornoAntesPix = null;
        mostrarTela("telaMenu");
        return;
      }

      if (telaAtual === "telaContratoConfirmado") {
        mostrarTela("telaMenu");
        return;
      }

      if (telaAtual === "telaComprovante") {
        if (passoCompAtual === 2) {
          if (origemComprovante === "PIX") {
            origemComprovante = "MENU";
            mostrarTela("telaPix");
            return;
          }
          if (origemComprovante === "CONTRATO") {
            origemComprovante = "MENU";
            mostrarTela("telaContrato");
            mostrarPassoContrato("PARCELAS");
            return;
          }
          mostrarPassoComprovante(1);
          return;
        }
        if (origemComprovante === "PIX") {
          origemComprovante = "MENU";
          mostrarTela("telaPix");
          return;
        }
        if (origemComprovante === "CONTRATO") {
          origemComprovante = "MENU";
          mostrarTela("telaContrato");
          mostrarPassoContrato("PARCELAS");
          return;
        }
        mostrarTela("telaMenu");
        return;
      }

      if (telaAtual === "telaCadastro") {
        if (passoCadastroAtual > 1) {
          mostrarPassoCadastro(passoCadastroAtual - 1);
          return;
        }
        if (origemCadastro === "AVISTA" || origemCadastro === "PARCELADO") {
          modoPagamento = origemCadastro;
          mostrarTela("telaPagamento");
          mostrarPassoPag(1);
          return;
        }
        if (origemCadastro === "CONTRATO") {
          mostrarTela("telaContrato");
          mostrarPassoContrato("BUSCA");
          return;
        }
        if (origemCadastro === "COMPROVANTE") {
          mostrarTela("telaComprovante");
          mostrarPassoComprovante(1);
          return;
        }
        mostrarTela("telaMenu");
        return;
      }

      if (telaAtual === "telaPagamento") {
        if (passoPagAtual === 5) {
          mostrarPassoPag(4);
          return;
        }
        if (passoPagAtual === 4) {
          mostrarPassoPag(modoPagamento === "PARCELADO" ? 3 : 2);
          return;
        }
        if (passoPagAtual === 3) {
          mostrarPassoPag(2);
          return;
        }
        if (passoPagAtual === 2) {
          mostrarPassoPag(1);
          return;
        }
        mostrarTela("telaMenu");
        return;
      }

      if (telaAtual === "telaContrato") {
        if (passoContratoAtual === "PARCELAS" || passoContratoAtual === "TEXTO_CONTRATO") {
          mostrarPassoContrato("OPCOES");
          return;
        }
        if (passoContratoAtual === "OPCOES") {
          if (contratosListaAtual.length > 1) {
            mostrarPassoContrato("LISTA");
          } else {
            mostrarPassoContrato("BUSCA");
          }
          return;
        }
        if (passoContratoAtual === "LISTA") {
          mostrarPassoContrato("BUSCA");
          return;
        }
        mostrarTela("telaMenu");
        return;
      }

      mostrarTela("telaMenu");
    };

    // ================= TELA 02: CADASTRO EM 04 ETAPAS + BUSCA AUTOMÁTICA POR CEP =================
    function atualizarIndicadorCadastro(passo) {
      const titulos = {
        1: "Etapa 01 de 04 — Seus dados",
        2: "Etapa 02 de 04 — Tipo do local",
        3: "Etapa 03 de 04 — Código de Endereçamento Postal (CEP)",
        4: "Etapa 04 de 04 — Endereço completo"
      };
      const badge = document.getElementById("cadBadgeEtapa");
      const texto = document.getElementById("cadTextoProgresso");
      if (badge) badge.textContent = titulos[passo] || titulos[1];
      if (texto) texto.textContent = `0${passo} de 04`;

      for (let i = 1; i <= 4; i++) {
        const barra = document.getElementById(`cadBarra${i}`);
        if (!barra) continue;
        barra.classList.toggle("bg-indigo-500", i <= passo);
        barra.classList.toggle("bg-slate-800", i > passo);
      }
    }

    function atualizarDestaqueTipoEndereco() {
      document.querySelectorAll(".cad-tipo-btn").forEach(btn => {
        btn.classList.remove("border-sky-400", "bg-sky-950/30");
        btn.classList.add("border-slate-700", "bg-slate-900/50");
      });
      const info = TIPOS_ENDERECO[cadTipoEndereco];
      if (info && info.btnId) {
        const ativo = document.getElementById(info.btnId);
        if (ativo) {
          ativo.classList.remove("border-slate-700", "bg-slate-900/50");
          ativo.classList.add("border-sky-400", "bg-sky-950/30");
        }
      }
      const pill = document.getElementById("cadPillTipoEscolhido");
      if (pill && info) {
        pill.textContent = `${info.icone} ${info.rotulo}`;
      }
    }

    function preencherInputsCepBloqueados(dados) {
      const log = dados?.logradouro || "";
      const bai = dados?.bairro || "";
      const cid = dados?.cidade || "";
      const est = dados?.estadoNome || obterNomeEstado(dados?.uf || "");

      const pLog = document.getElementById("cadCepPreviewLogradouro");
      const pBai = document.getElementById("cadCepPreviewBairro");
      const pCid = document.getElementById("cadCepPreviewCidade");
      const pEst = document.getElementById("cadCepPreviewUf");
      if (pLog) pLog.value = log || (dados ? "Não informado pelo Código de Endereçamento Postal (CEP)" : "");
      if (pBai) pBai.value = bai || (dados ? "Não informado pelo Código de Endereçamento Postal (CEP)" : "");
      if (pCid) pCid.value = cid;
      if (pEst) pEst.value = est;

      const cLog = document.getElementById("cadCepLogradouro");
      const cBai = document.getElementById("cadCepBairro");
      const cCid = document.getElementById("cadCepCidade");
      const cEst = document.getElementById("cadCepUf");
      if (cLog) cLog.value = log || (dados ? "Não informado pelo Código de Endereçamento Postal (CEP)" : "");
      if (cBai) cBai.value = bai || (dados ? "Não informado pelo Código de Endereçamento Postal (CEP)" : "");
      if (cCid) cCid.value = cid;
      if (cEst) cEst.value = est;
    }

    function mostrarPassoCadastro(passo) {
      passoCadastroAtual = passo;
      clearTimeout(timerAutoAvancoCep);
      ["cadPasso1", "cadPasso2", "cadPasso3", "cadPasso4"].forEach((id, idx) => {
        const el = document.getElementById(id);
        if (el) el.classList.toggle("hidden", idx + 1 !== passo);
      });
      atualizarIndicadorCadastro(passo);

      if (passo === 2) {
        atualizarDestaqueTipoEndereco();
      } else if (passo === 3) {
        atualizarDestaqueTipoEndereco();
        preencherInputsCepBloqueados(cadDadosCep);
      } else if (passo === 4) {
        prepararPassoEnderecoDetalhado();
      }
      rolarParaTopo();
    }
    window.mostrarPassoCadastro = mostrarPassoCadastro;

    window.limparErroCad = (passo) => {
      const el = document.getElementById(`erroCad${passo}`);
      if (el) el.textContent = "";
    };

    function limparCamposEnderecoFormulario() {
      cadTipoEndereco = "";
      cadDadosCep = null;
      ultimoCepAutoBuscado = "";
      clearTimeout(timerAutoBuscaCep);
      clearTimeout(timerAutoAvancoCep);

      [
        "cadCep",
        "cadCepPreviewLogradouro",
        "cadCepPreviewBairro",
        "cadCepPreviewCidade",
        "cadCepPreviewUf",
        "cadCepLogradouro",
        "cadCepBairro",
        "cadCepCidade",
        "cadCepUf",
        "cadAptoNomeCondominio",
        "cadAptoNumeroCondominio",
        "cadAptoTorre",
        "cadAptoNumero",
        "cadAptoComplemento",
        "cadPadraoNumero",
        "cadPadraoComplemento"
      ].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.value = "";
      });

      const status = document.getElementById("statusBuscaCep");
      if (status) status.textContent = "";
      const prev = document.getElementById("cadPreviaEnderecoWrap");
      if (prev) prev.classList.add("hidden");
      const avisoAnt = document.getElementById("cadAvisoEnderecoAnterior");
      if (avisoAnt) avisoAnt.classList.add("hidden");
      const aptoCompWrap = document.getElementById("cadAptoComplementoWrap");
      if (aptoCompWrap) aptoCompWrap.classList.add("hidden");
      const padraoCompWrap = document.getElementById("cadPadraoComplementoWrap");
      if (padraoCompWrap) padraoCompWrap.classList.add("hidden");
      atualizarDestaqueTipoEndereco();
    }

    window.abrirCadastro = (origem = "MENU", emailPrefill = "", dadosParciais = null) => {
      origemCadastro = origem;
      pastaCadastroEdicao = dadosParciais?.pasta || "";
      salvandoCadastro = false;

      const btn = document.getElementById("btnSalvarCadastro");
      btn.disabled = false;
      btn.textContent = "Salvar Cadastro e Continuar →";

      document.getElementById("cadNome").value = dadosParciais?.nome || "";
      document.getElementById("cadCpf").value = dadosParciais?.cpf || "";
      document.getElementById("cadTelefone").value = dadosParciais?.telefone || "";
      document.getElementById("cadEmail").value = emailPrefill || dadosParciais?.email || "";

      const badgeId = document.getElementById("cadBadgeIdCliente");
      if (badgeId) {
        const idExist = normalizarIdCliente(dadosParciais?.idCliente || "");
        if (idExist) {
          badgeId.textContent = `ID do cliente: ${idExist}`;
          badgeId.classList.remove("hidden");
        } else {
          badgeId.textContent = "";
          badgeId.classList.add("hidden");
        }
      }

      limparCamposEnderecoFormulario();
      ["erroCad1", "erroCad3", "erroCad4"].forEach(id => {
        const el = document.getElementById(id);
        if (el) el.textContent = "";
      });

      const det = dadosParciais?.enderecoDetalhes;
      if (det && typeof det === "object") {
        const tipoMapeado = mapearTipoLegado(det.tipo);
        if (TIPOS_ENDERECO[tipoMapeado]) cadTipoEndereco = tipoMapeado;
        const cepLimpoDet = String(det.cep || "").replace(/\D/g, "");
        if (cepLimpoDet.length === 8) {
          const estadoNomeDet = obterNomeEstado(det.estadoNome || det.uf || "");
          cadDadosCep = {
            cep: formatarCepStr(cepLimpoDet),
            logradouro: expandirAbreviacoesEndereco(det.logradouro || ""),
            bairro: expandirAbreviacoesEndereco(det.bairro || ""),
            cidade: det.cidade || "",
            uf: det.uf || "",
            estadoNome: estadoNomeDet,
            temLogradouro: Boolean(det.logradouro),
            temBairro: Boolean(det.bairro)
          };
          ultimoCepAutoBuscado = cepLimpoDet;
          document.getElementById("cadCep").value = cadDadosCep.cep;
        }
        const cepGeralDet = Boolean(cadDadosCep && (!cadDadosCep.temLogradouro || !cadDadosCep.temBairro));
        if (tipoMapeado === "APARTAMENTO") {
          document.getElementById("cadAptoNomeCondominio").value = det.nomeCondominio || "";
          document.getElementById("cadAptoNumeroCondominio").value = formatarNumeroPrincipalEndereco(det.numeroCondominio || "");
          const torreNorm = normalizarTorreOuBloco(det.torre || "");
          document.getElementById("cadAptoTorre").value = torreNorm ? (torreNorm.rotulo === "Bloco" ? `Bloco ${torreNorm.valor}` : torreNorm.valor) : "";
          document.getElementById("cadAptoNumero").value = formatarNumeroPrincipalEndereco(String(det.apartamento || "").replace(/^apartamento\s*:?\s*/i, ""));
          document.getElementById("cadAptoComplemento").value = cepGeralDet ? (det.complemento || "") : "";
        } else {
          document.getElementById("cadPadraoNumero").value = formatarNumeroPrincipalEndereco(det.numero || det.numeroCasa || "");
          document.getElementById("cadPadraoComplemento").value = cepGeralDet ? (det.complemento || "") : "";
        }
      } else if (dadosParciais?.endereco && String(dadosParciais.endereco).trim() && String(dadosParciais.endereco).trim() !== "-") {
        const avisoAnt = document.getElementById("cadAvisoEnderecoAnterior");
        const txtAnt = document.getElementById("cadTextoEnderecoAnterior");
        if (avisoAnt && txtAnt) {
          txtAnt.textContent = `Endereço registrado anteriormente: ${dadosParciais.endereco}`;
          avisoAnt.classList.remove("hidden");
        }
      }

      const msgEl = document.getElementById("msgOrigemCadastro");
      const tituloEl = document.getElementById("tituloCadastro");
      if (dadosParciais && !clienteCadastroCompleto(dadosParciais)) {
        tituloEl.textContent = "📝 Complete seu cadastro";
        msgEl.textContent = "Encontramos seu e-mail, mas faltam informações obrigatórias ou o endereço completo. Preencha abaixo para continuar.";
        msgEl.classList.remove("hidden");
      } else if (origem === "AVISTA" || origem === "PARCELADO") {
        tituloEl.textContent = "📝 Cadastro rápido";
        msgEl.textContent = "Não encontramos esse e-mail cadastrado. Faça seu cadastro completo em 04 passos rápidos para continuar seu pagamento.";
        msgEl.classList.remove("hidden");
      } else if (origem === "CONTRATO") {
        tituloEl.textContent = "📝 Cadastro de cliente";
        msgEl.textContent = "Esse e-mail ainda não está cadastrado. Complete seu cadastro para acessar seu histórico futuramente.";
        msgEl.classList.remove("hidden");
      } else if (origem === "COMPROVANTE") {
        tituloEl.textContent = "📝 Cadastro rápido";
        msgEl.textContent = "Não encontramos esse e-mail. Complete seu cadastro abaixo para continuar e enviar seu comprovante.";
        msgEl.classList.remove("hidden");
      } else {
        tituloEl.textContent = "📝 Pré-Cadastro";
        msgEl.classList.add("hidden");
      }

      mostrarTela("telaCadastro");
      mostrarPassoCadastro(1);
    };

    window.avancarCadastroDados = () => {
      const nome = document.getElementById("cadNome").value.trim();
      const cpf = document.getElementById("cadCpf").value.trim();
      const tel = document.getElementById("cadTelefone").value.trim();
      const email = document.getElementById("cadEmail").value.trim().toLowerCase();
      const erro = document.getElementById("erroCad1");

      if (!nome || nome.length < 3) {
        erro.textContent = "Informe seu nome completo.";
        document.getElementById("cadNome").focus();
        return;
      }
      if (nome.split(/\s+/).filter(p => p.length >= 2).length < 2) {
        erro.textContent = "Informe seu nome e sobrenome completos.";
        document.getElementById("cadNome").focus();
        return;
      }
      if (!validarCPF(cpf)) {
        erro.textContent = "Cadastro de Pessoas Físicas (CPF) inválido. Digite os 11 números corretos.";
        document.getElementById("cadCpf").focus();
        return;
      }
      if (!validarTelefone(tel)) {
        erro.textContent = "Telefone inválido. Digite o código de área mais o número (10 ou 11 números).";
        document.getElementById("cadTelefone").focus();
        return;
      }
      if (!validarEmail(email)) {
        erro.textContent = "Informe um e-mail válido.";
        document.getElementById("cadEmail").focus();
        return;
      }

      erro.textContent = "";
      mostrarPassoCadastro(2);
    };

    window.selecionarTipoEndereco = (tipo) => {
      if (!TIPOS_ENDERECO[tipo]) return;
      cadTipoEndereco = tipo;
      atualizarDestaqueTipoEndereco();
      mostrarPassoCadastro(3);

      const cepInput = document.getElementById("cadCep");
      if (cepInput) {
        setTimeout(() => {
          if (cepInput.value.replace(/\D/g, "").length < 8) {
            cepInput.focus();
          }
        }, 120);
      }
    };

    window.aoDigitarCep = () => {
      document.getElementById("erroCad3").textContent = "";
      const digitos = document.getElementById("cadCep").value.replace(/\D/g, "");
      const status = document.getElementById("statusBuscaCep");
      clearTimeout(timerAutoBuscaCep);
      clearTimeout(timerAutoAvancoCep);

      if (digitos.length < 8) {
        cadDadosCep = null;
        ultimoCepAutoBuscado = "";
        preencherInputsCepBloqueados(null);
        if (status) status.textContent = digitos.length > 0 ? `${digitos.length} de 08 números` : "";
        return;
      }

      const cepAtualDados = String(cadDadosCep?.cep || "").replace(/\D/g, "");
      if (digitos === cepAtualDados && cadDadosCep) {
        if (status) status.textContent = "✅ Código de Endereçamento Postal (CEP) encontrado!";
        return;
      }

      if (digitos !== ultimoCepAutoBuscado && !buscandoCep) {
        ultimoCepAutoBuscado = digitos;
        timerAutoBuscaCep = setTimeout(() => {
          buscarCepCadastro(true);
        }, 180);
      }
    };

    async function consultarViaCepOuBrasilApi(cepDigitos) {
      let dadosViaCep = null;
      let erroRede = false;

      try {
        const resp = await fetchComTimeout(`https://viacep.com.br/ws/${cepDigitos}/json/`, {}, 9000);
        if (resp.ok) {
          const json = await resp.json();
          if (json && json.erro === true) {
            return { encontrado: false, motivo: "Código de Endereçamento Postal (CEP) não encontrado. Confira os 08 números." };
          }
          if (json && json.localidade && json.uf) {
            const log = expandirAbreviacoesEndereco(json.logradouro || "");
            const bai = expandirAbreviacoesEndereco(json.bairro || "");
            const cid = String(json.localidade || "").trim();
            const uf = String(json.uf || "").trim().toUpperCase();
            dadosViaCep = {
              cep: formatarCepStr(cepDigitos),
              logradouro: log,
              bairro: bai,
              cidade: cid,
              uf,
              estadoNome: obterNomeEstado(uf),
              temLogradouro: Boolean(log),
              temBairro: Boolean(bai)
            };
          }
        }
      } catch (e) {
        erroRede = true;
      }

      if (dadosViaCep) return { encontrado: true, dados: dadosViaCep };

      try {
        const resp2 = await fetchComTimeout(`https://brasilapi.com.br/api/cep/v2/${cepDigitos}`, {}, 9000);
        if (resp2.status === 404) {
          return { encontrado: false, motivo: "Código de Endereçamento Postal (CEP) não encontrado. Confira os 08 números." };
        }
        if (resp2.ok) {
          const j2 = await resp2.json();
          if (j2 && j2.city && j2.state) {
            const log = expandirAbreviacoesEndereco(j2.street || "");
            const bai = expandirAbreviacoesEndereco(j2.neighborhood || "");
            const cid = String(j2.city || "").trim();
            const uf = String(j2.state || "").trim().toUpperCase();
            return {
              encontrado: true,
              dados: {
                cep: formatarCepStr(cepDigitos),
                logradouro: log,
                bairro: bai,
                cidade: cid,
                uf,
                estadoNome: obterNomeEstado(uf),
                temLogradouro: Boolean(log),
                temBairro: Boolean(bai)
              }
            };
          }
        }
      } catch (e) {
        erroRede = true;
      }

      return {
        encontrado: false,
        motivo: erroRede
          ? "Sem conexão ao consultar o Código de Endereçamento Postal (CEP). Verifique sua internet e tente novamente."
          : "Não foi possível consultar este Código de Endereçamento Postal (CEP) agora. Tente novamente."
      };
    }

    window.buscarCepCadastro = async (automatico = false) => {
      if (buscandoCep) return;
      clearTimeout(timerAutoBuscaCep);
      clearTimeout(timerAutoAvancoCep);

      const cepInput = document.getElementById("cadCep");
      const digitos = cepInput.value.replace(/\D/g, "");
      const erro = document.getElementById("erroCad3");
      const status = document.getElementById("statusBuscaCep");
      const btn = document.getElementById("btnBuscarCep");

      if (!cadTipoEndereco) {
        mostrarPassoCadastro(2);
        return;
      }

      if (digitos.length !== 8) {
        if (!automatico) {
          erro.textContent = "Digite os 08 números do Código de Endereçamento Postal (CEP).";
          cepInput.focus();
        }
        return;
      }

      const cepJaCarregado = String(cadDadosCep?.cep || "").replace(/\D/g, "");
      if (!automatico && cadDadosCep && cepJaCarregado === digitos) {
        erro.textContent = "";
        mostrarPassoCadastro(4);
        return;
      }

      buscandoCep = true;
      erro.textContent = "";
      if (status) status.textContent = "Buscando...";
      btn.disabled = true;
      btn.textContent = "Buscando Código de Endereçamento Postal (CEP)...";

      try {
        const res = await consultarViaCepOuBrasilApi(digitos);
        if (!res.encontrado) {
          cadDadosCep = null;
          preencherInputsCepBloqueados(null);
          if (status) status.textContent = "";
          erro.textContent = res.motivo || "Código de Endereçamento Postal (CEP) não encontrado.";
          return;
        }

        cadDadosCep = res.dados;
        cepInput.value = cadDadosCep.cep;
        ultimoCepAutoBuscado = digitos;
        preencherInputsCepBloqueados(cadDadosCep);
        if (status) status.textContent = "✅ Encontrado! Avançando...";
        mostrarToast("Código de Endereçamento Postal (CEP) encontrado!", "sucesso");

        if (automatico) {
          timerAutoAvancoCep = setTimeout(() => {
            if (telaAtual === "telaCadastro" && passoCadastroAtual === 3 && cadDadosCep) {
              mostrarPassoCadastro(4);
            }
          }, 550);
        } else {
          mostrarPassoCadastro(4);
        }
      } finally {
        buscandoCep = false;
        btn.disabled = false;
        btn.textContent = "Buscar Código de Endereçamento Postal (CEP) e continuar →";
      }
    };

    window.marcarSemNumero = () => {
      const inp = document.getElementById("cadPadraoNumero");
      if (inp) {
        inp.value = "Sem número";
        limparErroCad(4);
        atualizarPreviaEnderecoFinal();
      }
    };

    function montarDetalhesEnderecoAtuais() {
      const info = TIPOS_ENDERECO[cadTipoEndereco];
      const d = cadDadosCep;
      if (!info || !d) return null;

      const logradouro = expandirAbreviacoesEndereco(d.logradouro || "");
      const bairro = expandirAbreviacoesEndereco(d.bairro || "");
      const cidade = String(d.cidade || "").trim();
      const uf = String(d.uf || "").trim().toUpperCase();
      const estadoNome = obterNomeEstado(d.estadoNome || uf);
      const cepGeralIncompleto = !logradouro || !bairro;

      const base = {
        tipo: cadTipoEndereco,
        tipoRotulo: info.rotulo,
        cep: d.cep,
        logradouro,
        bairro,
        cidade,
        uf,
        estadoNome
      };

      if (info.ehApartamento) {
        return {
          ...base,
          nomeCondominio: formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadAptoNomeCondominio").value.trim()).replace(/^condom[ií]nio\s*:?\s*/i, "").trim()),
          numeroCondominio: formatarNumeroPrincipalEndereco(document.getElementById("cadAptoNumeroCondominio").value),
          torre: formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadAptoTorre").value.trim())),
          apartamento: formatarNumeroPrincipalEndereco(expandirAbreviacoesEndereco(document.getElementById("cadAptoNumero").value.trim()).replace(/^apartamento\s*:?\s*/i, "").trim()),
          complemento: cepGeralIncompleto ? formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadAptoComplemento").value.trim())) : ""
        };
      }

      return {
        ...base,
        numero: formatarNumeroPrincipalEndereco(document.getElementById("cadPadraoNumero").value),
        complemento: cepGeralIncompleto ? formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadPadraoComplemento").value.trim())) : ""
      };
    }

    function prepararPassoEnderecoDetalhado() {
      const info = TIPOS_ENDERECO[cadTipoEndereco];
      const d = cadDadosCep;
      if (!info) {
        mostrarPassoCadastro(2);
        return;
      }
      if (!d) {
        mostrarPassoCadastro(3);
        return;
      }

      document.getElementById("cadTituloPasso4").textContent = info.tituloPasso4;
      document.getElementById("cadSubtituloPasso4").textContent = info.subtituloPasso4;
      document.getElementById("cadResumoTipoCep").textContent = `${info.icone} ${info.rotulo} • Código de Endereçamento Postal (CEP) ${d.cep}`;

      preencherInputsCepBloqueados(d);

      const cepGeralIncompleto = !(d.temLogradouro && d.temBairro);
      document.getElementById("cadAvisoCepGeral").classList.toggle("hidden", !cepGeralIncompleto);

      const aptoWrap = document.getElementById("cadCamposApartamento");
      const padraoWrap = document.getElementById("cadCamposPadrao");
      const aptoCompWrap = document.getElementById("cadAptoComplementoWrap");
      const padraoCompWrap = document.getElementById("cadPadraoComplementoWrap");

      if (!cepGeralIncompleto) {
        document.getElementById("cadAptoComplemento").value = "";
        document.getElementById("cadPadraoComplemento").value = "";
      }

      if (info.ehApartamento) {
        aptoWrap.classList.remove("hidden");
        padraoWrap.classList.add("hidden");
        if (aptoCompWrap) aptoCompWrap.classList.toggle("hidden", !cepGeralIncompleto);
        if (padraoCompWrap) padraoCompWrap.classList.add("hidden");
      } else {
        aptoWrap.classList.add("hidden");
        padraoWrap.classList.remove("hidden");
        if (aptoCompWrap) aptoCompWrap.classList.add("hidden");
        if (padraoCompWrap) padraoCompWrap.classList.toggle("hidden", !cepGeralIncompleto);
        document.getElementById("cadLabelNumeroPadrao").textContent = info.labelNumero;
        document.getElementById("cadPadraoNumero").placeholder = info.placeholderNumero;
      }

      limparErroCad(4);
      atualizarPreviaEnderecoFinal();
    }

    window.atualizarPreviaEnderecoFinal = () => {
      const wrap = document.getElementById("cadPreviaEnderecoWrap");
      const txt = document.getElementById("cadPreviaEnderecoTexto");
      if (!wrap || !txt) return;

      const det = montarDetalhesEnderecoAtuais();
      const info = TIPOS_ENDERECO[cadTipoEndereco];
      if (!det || !info) {
        wrap.classList.add("hidden");
        return;
      }

      const temAlgumDadoLocal = info.ehApartamento
        ? Boolean(det.nomeCondominio || det.numeroCondominio || det.torre || det.apartamento || det.complemento)
        : Boolean(det.numero || det.complemento);

      if (!temAlgumDadoLocal) {
        wrap.classList.add("hidden");
        return;
      }

      txt.innerHTML = formatarEnderecoHtml("", det, true);
      wrap.classList.remove("hidden");
    };

    function coletarEValidarEnderecoCompleto() {
      const info = TIPOS_ENDERECO[cadTipoEndereco];
      const d = cadDadosCep;
      const erro = document.getElementById("erroCad4");

      if (!info) {
        mostrarPassoCadastro(2);
        return null;
      }
      if (!d || !d.cidade || !d.uf) {
        mostrarPassoCadastro(3);
        return null;
      }

      const logradouro = expandirAbreviacoesEndereco(d.logradouro || "");
      const bairro = expandirAbreviacoesEndereco(d.bairro || "");
      const cidade = String(d.cidade || "").trim();
      const uf = String(d.uf || "").trim().toUpperCase();
      const estadoNome = obterNomeEstado(d.estadoNome || uf);
      const cepGeralIncompleto = !logradouro || !bairro;

      if (info.ehApartamento) {
        const nomeCondominio = formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadAptoNomeCondominio").value.trim()).replace(/^condom[ií]nio\s*:?\s*/i, "").trim());
        const numeroCondominio = formatarNumeroPrincipalEndereco(document.getElementById("cadAptoNumeroCondominio").value);
        const torreRaw = document.getElementById("cadAptoTorre").value.trim();
        const torreInfo = normalizarTorreOuBloco(torreRaw);
        const torreFormatada = torreInfo ? (torreInfo.rotulo === "Bloco" ? `Bloco ${torreInfo.valor}` : torreInfo.valor) : "";
        const apartamento = formatarNumeroPrincipalEndereco(expandirAbreviacoesEndereco(document.getElementById("cadAptoNumero").value.trim()).replace(/^apartamento\s*:?\s*/i, "").trim());
        const complemento = cepGeralIncompleto
          ? formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadAptoComplemento").value.trim()))
          : "";

        if (!nomeCondominio) {
          erro.textContent = "Informe o nome do condomínio.";
          document.getElementById("cadAptoNomeCondominio").focus();
          return null;
        }
        if (!numeroCondominio) {
          erro.textContent = "Informe o número do condomínio.";
          document.getElementById("cadAptoNumeroCondominio").focus();
          return null;
        }
        if (!torreFormatada) {
          erro.textContent = "Informe a torre.";
          document.getElementById("cadAptoTorre").focus();
          return null;
        }
        if (!apartamento) {
          erro.textContent = "Informe o número do apartamento.";
          document.getElementById("cadAptoNumero").focus();
          return null;
        }
        if (cepGeralIncompleto && !complemento) {
          erro.textContent = "Como o Código de Endereçamento Postal (CEP) é geral da cidade, informe o logradouro e o bairro.";
          document.getElementById("cadAptoComplemento").focus();
          return null;
        }

        const enderecoDetalhes = {
          tipo: cadTipoEndereco,
          tipoRotulo: info.rotulo,
          cep: d.cep,
          logradouro,
          bairro,
          cidade,
          uf,
          estadoNome,
          nomeCondominio,
          numeroCondominio,
          torre: torreFormatada,
          apartamento,
          complemento
        };
        return {
          endereco: formatarEnderecoDetalhado("", enderecoDetalhes, true),
          enderecoDetalhes
        };
      }

      const numero = formatarNumeroPrincipalEndereco(document.getElementById("cadPadraoNumero").value);
      const complemento = cepGeralIncompleto
        ? formatarNumerosEnderecoComZero(expandirAbreviacoesEndereco(document.getElementById("cadPadraoComplemento").value.trim()))
        : "";

      if (!numero) {
        erro.textContent = "Informe o número do local (ou toque em 'Sem número').";
        document.getElementById("cadPadraoNumero").focus();
        return null;
      }
      if (cepGeralIncompleto && !complemento) {
        erro.textContent = "Como o Código de Endereçamento Postal (CEP) é geral da cidade, informe o logradouro e o bairro.";
        document.getElementById("cadPadraoComplemento").focus();
        return null;
      }

      const enderecoDetalhes = {
        tipo: cadTipoEndereco,
        tipoRotulo: info.rotulo,
        cep: d.cep,
        logradouro,
        bairro,
        cidade,
        uf,
        estadoNome,
        numero,
        complemento
      };
      return {
        endereco: formatarEnderecoDetalhado("", enderecoDetalhes, true),
        enderecoDetalhes
      };
    }

    window.salvarCadastro = async () => {
      if (salvandoCadastro) return;

      const nome = document.getElementById("cadNome").value.trim();
      const cpf = document.getElementById("cadCpf").value.trim();
      const telefone = document.getElementById("cadTelefone").value.trim();
      const email = document.getElementById("cadEmail").value.trim().toLowerCase();
      const erro = document.getElementById("erroCad4");
      const btn = document.getElementById("btnSalvarCadastro");

      if (!nome || nome.split(/\s+/).filter(p => p.length >= 2).length < 2 || !validarCPF(cpf) || !validarTelefone(telefone) || !validarEmail(email)) {
        mostrarPassoCadastro(1);
        avancarCadastroDados();
        return;
      }

      const endRes = coletarEValidarEnderecoCompleto();
      if (!endRes) return;

      erro.textContent = "";
      salvandoCadastro = true;
      btn.disabled = true;
      btn.textContent = "Verificando e salvando na nuvem...";

      try {
        const duplicado = await verificarEmailDuplicadoNoBanco(email, pastaCadastroEdicao);
        if (duplicado) {
          erro.textContent = "Este e-mail já está cadastrado. Volte para informar seu e-mail e acessar diretamente.";
          mostrarToast("E-mail já cadastrado na nuvem.", "aviso");
          return;
        }

        const agoraISO = new Date().toISOString();
        const idxKey = chaveEmail(email);

        let idCliente = "";
        let pasta = pastaCadastroEdicao || "";
        let cadAnt = null;

        if (pasta) {
          const [snapCliAnt, snapPreAnt] = await Promise.all([
            get(ref(db, `${RAIZ}/${pasta}/cadastro`)),
            get(ref(db, `${PRE_CADASTROS}/${pasta}/cadastro`))
          ]);
          cadAnt = snapCliAnt.exists() ? snapCliAnt.val() : (snapPreAnt.exists() ? snapPreAnt.val() : null);
          idCliente = normalizarIdCliente(cadAnt?.idCliente || "");
        }

        if (!idCliente) {
          idCliente = await gerarIdClienteUnico();
        }
        if (!pasta) {
          pasta = montarPastaUnicaCliente(idCliente, nome);
        }

        const dados = {
          idCliente,
          nome,
          cpf,
          telefone,
          email,
          endereco: endRes.endereco,
          enderecoDetalhes: endRes.enderecoDetalhes,
          atualizadoEm: agoraISO,
          atualizadoEmTexto: formatarDataHoraPorExtenso(agoraISO),
          cadastradoEm: cadAnt?.cadastradoEm || agoraISO
        };

        await set(ref(db, `${PRE_CADASTROS}/${pasta}/cadastro`), dados);
        await set(ref(db, `${EMAILS_INDEX}/${idxKey}`), { email, pasta, idCliente, atualizadoEm: agoraISO });
        await set(ref(db, `${INDICE_EMAIL}/${idxKey}`), { email, pasta, idCliente, atualizadoEm: agoraISO });
        await set(ref(db, `${IDS_CLIENTES}/${idCliente}`), { email, pasta, nome, atualizadoEm: agoraISO });

        // Remove índice antigo caso o cliente tenha trocado de e-mail ao completar o cadastro
        const emailAnterior = String(cadAnt?.email || "").trim().toLowerCase();
        if (pastaCadastroEdicao && emailAnterior && emailAnterior !== email) {
          const oldIdxKey = chaveEmail(emailAnterior);
          try {
            const [s1, s2] = await Promise.all([
              get(ref(db, `${EMAILS_INDEX}/${oldIdxKey}`)),
              get(ref(db, `${INDICE_EMAIL}/${oldIdxKey}`))
            ]);
            if (s1.exists() && s1.val()?.pasta === pasta) await remove(ref(db, `${EMAILS_INDEX}/${oldIdxKey}`));
            if (s2.exists() && s2.val()?.pasta === pasta) await remove(ref(db, `${INDICE_EMAIL}/${oldIdxKey}`));
          } catch (e) {}
        }

        const snapCliExiste = await get(ref(db, `${RAIZ}/${pasta}/cadastro`));
        if (snapCliExiste.exists()) {
          await set(ref(db, `${RAIZ}/${pasta}/cadastro`), dados);
        }

        clienteAtual = { ...dados, pasta };
        salvarUltimoClienteLocal(clienteAtual);
        pastaCadastroEdicao = "";
        mostrarToast(`Cadastro salvo! ID do cliente: ${idCliente}`, "sucesso");

        if (origemCadastro === "AVISTA" || origemCadastro === "PARCELADO") {
          modoPagamento = origemCadastro;
          mostrarTela("telaPagamento");
          mostrarPassoPag(2);
          return;
        }

        if (origemCadastro === "CONTRATO") {
          document.getElementById("buscaEmailContrato").value = email;
          mostrarTela("telaContrato");
          await buscarContratosPorEmail();
          return;
        }

        if (origemCadastro === "COMPROVANTE") {
          await abrirFormularioComprovanteParaCliente(clienteAtual);
          return;
        }

        mostrarTela("telaMenu");
      } catch (e) {
        erro.textContent = "Erro ao salvar cadastro na nuvem: " + (e?.message || "tente novamente.");
      } finally {
        salvandoCadastro = false;
        btn.disabled = false;
        btn.textContent = "Salvar Cadastro e Continuar →";
      }
    };

    // ================= TELA 03: FLUXO DE PAGAMENTO (À VISTA / PARCELADO) =================
    window.iniciarPagamento = (modo) => {
      modoPagamento = modo;
      clienteAtual = null;
      pedidoTmp = null;
      document.getElementById("buscaEmailPag").value = "";
      document.getElementById("erroPag1").textContent = "";
      document.getElementById("valorServico").value = "";
      document.getElementById("dataPrimeiraParcela").value = "";
      document.getElementById("horaVencimento").value = "";
      document.getElementById("erroPag2").textContent = "";
      document.getElementById("aceiteCheck").checked = false;
      document.getElementById("btnFinalizar").disabled = true;

      const btn = document.getElementById("btnVerificarEmailPag");
      btn.disabled = false;
      btn.textContent = "Verificar e continuar →";

      atualizarAtalhoUltimoCliente("pagAtalhoUltimoCliente", "pagUltimoNome", "pagUltimoEmail");

      const badge = document.getElementById("badgeModoPag");
      const titulo1 = document.getElementById("tituloPagPasso1");
      if (modo === "AVISTA") {
        badge.textContent = "Pagamento à Vista — Passo 01";
        titulo1.textContent = "💵 Pagamento à Vista — informe seu e-mail";
      } else {
        badge.textContent = "Pagamento Parcelado — Passo 01";
        titulo1.textContent = "📆 Pagamento Parcelado — informe seu e-mail";
      }

      mostrarTela("telaPagamento");
      mostrarPassoPag(1);
    };

    function atualizarTextosValorEVencimento() {
      const titulo2 = document.getElementById("tituloPagPasso2");
      const labelData = document.getElementById("labelDataVenc");
      const labelHora = document.getElementById("labelHoraVenc");
      const btnCont = document.getElementById("btnContinuarValor");
      const subFinal = document.getElementById("subtituloPassoFinal");
      const inpData = document.getElementById("dataPrimeiraParcela");

      if (inpData) inpData.min = hojeLocalISO();

      if (modoPagamento === "AVISTA") {
        titulo2.textContent = "💵 Informe o valor à vista e o vencimento";
        labelData.textContent = "📅 Data de vencimento (obrigatório) *";
        labelHora.textContent = "⏰ Hora limite de vencimento (obrigatório) *";
        btnCont.textContent = "Conferir Dados →";
        subFinal.textContent = "Logo após aceitar, enviamos o contrato em PDF para o seu e-mail e para a empresa e abrimos o QR Code Pix.";
      } else {
        titulo2.textContent = "📆 Informe o valor total e o 01º vencimento";
        labelData.textContent = "📅 Data da 01ª parcela (obrigatório) *";
        labelHora.textContent = "⏰ Hora limite das parcelas (obrigatório) *";
        btnCont.textContent = "Ver Opções de Parcelamento →";
        subFinal.textContent = "Logo após aceitar, enviamos o contrato em PDF para o seu e-mail e para a empresa e confirmamos o parcelamento.";
      }
    }

    function mostrarPassoPag(passo) {
      passoPagAtual = passo;
      ["pagPasso1", "pagPasso2", "pagPasso3", "pagPasso4", "pagPasso5"].forEach((id, idx) => {
        document.getElementById(id).classList.toggle("hidden", idx + 1 !== passo);
      });

      if (passo === 2 && clienteAtual) {
        atualizarTextosValorEVencimento();
        const tagId = clienteAtual.idCliente
          ? `<span class="inline-block mb-1 px-2 py-0.5 rounded bg-emerald-600/25 border border-emerald-500/40 text-emerald-300 font-mono text-[11px] font-bold">ID: ${escHtml(clienteAtual.idCliente)}</span><br />`
          : "";
        document.getElementById("clienteResumoPag").innerHTML = `
          ${tagId}
          <strong class="text-sky-300">Cliente verificado:</strong> ${escHtml(clienteAtual.nome)}<br />
          <span class="text-xs text-slate-300">
            Cadastro de Pessoas Físicas (CPF): ${escHtml(mascararCPF(clienteAtual.cpf))} • Tel.: ${escHtml(clienteAtual.telefone)}<br />
            E-mail: ${escHtml(clienteAtual.email)}<br />
            Endereço: ${formatarEnderecoHtml(clienteAtual.endereco, clienteAtual.enderecoDetalhes)}
          </span>
        `;
        atualizarResumoValor();
      }
      rolarParaTopo();
    }

    window.verificarEmailPag = async () => {
      const email = document.getElementById("buscaEmailPag").value.trim().toLowerCase();
      const erro = document.getElementById("erroPag1");
      const btn = document.getElementById("btnVerificarEmailPag");

      if (!validarEmail(email)) {
        erro.textContent = "Digite um e-mail válido.";
        return;
      }

      erro.textContent = "";
      btn.disabled = true;
      btn.textContent = "Verificando na nuvem...";

      try {
        const encontrado = await buscarClienteNoBanco(email);
        if (!encontrado) {
          mostrarToast("E-mail não cadastrado. Abrindo cadastro rápido...", "aviso");
          abrirCadastro(modoPagamento, email, null);
          return;
        }

        if (!clienteCadastroCompleto(encontrado)) {
          mostrarToast("Complete os dados obrigatórios do cadastro para continuar.", "aviso");
          abrirCadastro(modoPagamento, email, encontrado);
          return;
        }

        clienteAtual = encontrado;
        salvarUltimoClienteLocal(clienteAtual);
        mostrarToast("Cadastro verificado com sucesso!", "sucesso");
        mostrarPassoPag(2);
      } catch (e) {
        erro.textContent = "Erro ao consultar cadastro na nuvem: " + (e?.message || "verifique sua internet.");
      } finally {
        btn.disabled = false;
        btn.textContent = "Verificar e continuar →";
      }
    };

    window.irCadastroPagamento = () => {
      const emailDigitado = document.getElementById("buscaEmailPag").value.trim().toLowerCase();
      abrirCadastro(modoPagamento, validarEmail(emailDigitado) ? emailDigitado : "", null);
    };

    window.somarValorRapido = (extra) => {
      const inp = document.getElementById("valorServico");
      if (!inp) return;
      const atual = obterValorMoeda(inp);
      definirValorMoeda(inp, Math.max(0, atual + Number(extra || 0)));
      document.getElementById("erroPag2").textContent = "";
      atualizarResumoValor();
    };

    window.limparValorServico = () => {
      const inp = document.getElementById("valorServico");
      if (!inp) return;
      inp.value = "";
      document.getElementById("erroPag2").textContent = "";
      atualizarResumoValor();
    };

    window.aoMudarDataHoraVenc = () => {
      document.getElementById("erroPag2").textContent = "";
      atualizarResumoValor();
    };

    window.atualizarResumoValor = () => {
      const v = obterValorMoeda(document.getElementById("valorServico"));
      const dataVenc = document.getElementById("dataPrimeiraParcela").value;
      const horaVenc = document.getElementById("horaVencimento").value;
      const box = document.getElementById("resumoValor");

      if (!v || v <= 0) {
        box.innerHTML = "Digite o valor e escolha a data e a hora de vencimento para continuar.";
        return;
      }

      const dataFmt = dataVenc
        ? `<strong class="text-slate-100">${formatarDataBR(dataVenc)}</strong>`
        : `<span class="text-amber-300 font-semibold">ainda não escolhida</span>`;
      const horaFmt = horaVenc
        ? `<strong class="text-slate-100">${escHtml(normalizarHora(horaVenc))}</strong>`
        : `<span class="text-amber-300 font-semibold">ainda não escolhida</span>`;

      if (modoPagamento === "AVISTA") {
        box.innerHTML = `
          <div>Modalidade: <strong class="text-emerald-400">Pagamento à Vista (sem juros)</strong></div>
          <div>Valor total final: <strong class="text-emerald-400">${escHtml(formatarReal(v))}</strong></div>
          <div>Vencimento: ${dataFmt} às ${horaFmt}</div>
        `;
      } else {
        const jurosPct = Number(configEmpresaAtual.jurosPercentual ?? 100);
        const jurosVal = Number(((v * jurosPct) / 100).toFixed(2));
        const total = Number((v + jurosVal).toFixed(2));
        const maxParc = Number(configEmpresaAtual.maxParcelas ?? 6);
        const jurosResumo = jurosPct > 0
          ? `Juros de parcelamento (${padZeroNumero(jurosPct)}%): <strong class="text-amber-300">${escHtml(formatarReal(jurosVal))}</strong>`
          : `Juros de parcelamento: <strong class="text-emerald-400">R$ 0,00 (sem juros)</strong>`;
        box.innerHTML = `
          <div>Valor original: <strong class="text-slate-100">${escHtml(formatarReal(v))}</strong></div>
          <div>${jurosResumo}</div>
          <div>Total final parcelado: <strong class="text-emerald-400">${escHtml(formatarReal(total))}</strong> (de 02 até ${padZeroNumero(maxParc)} parcelas)</div>
          <div>01º vencimento: ${dataFmt} às ${horaFmt}</div>
        `;
      }
    };

    window.confirmarValorPag = () => {
      const valor = obterValorMoeda(document.getElementById("valorServico"));
      const dataVenc = document.getElementById("dataPrimeiraParcela").value;
      const horaVenc = document.getElementById("horaVencimento").value;
      const erro = document.getElementById("erroPag2");

      if (!valor || valor <= 0) {
        erro.textContent = "Informe um valor maior que R$ 0,00.";
        document.getElementById("valorServico").focus();
        return;
      }
      if (!dataVenc) {
        erro.textContent = "É obrigatório escolher a data de vencimento.";
        document.getElementById("dataPrimeiraParcela").focus();
        return;
      }
      if (dataVenc < hojeLocalISO()) {
        erro.textContent = "A data de vencimento não pode ser anterior a hoje.";
        document.getElementById("dataPrimeiraParcela").focus();
        return;
      }
      if (!horaVenc) {
        erro.textContent = "É obrigatório escolher a hora limite de vencimento.";
        document.getElementById("horaVencimento").focus();
        return;
      }

      const dtLimite = montarDataLocal(dataVenc, horaVenc);
      if (dtLimite.getTime() < Date.now() - 60000) {
        erro.textContent = "A data e a hora de vencimento escolhidas já passaram. Escolha um horário futuro.";
        document.getElementById("horaVencimento").focus();
        return;
      }

      erro.textContent = "";
      const tituloModalidade = modoPagamento === "AVISTA" ? "Pagamento à Vista" : "Pagamento Parcelado";

      pedidoTmp = {
        valor,
        descricao: tituloModalidade,
        descricaoServico: "",
        jurosPercentual: modoPagamento === "AVISTA" ? 0 : Number(configEmpresaAtual.jurosPercentual ?? 100),
        dataPrimeiraParcela: dataVenc,
        horaVencimento: normalizarHora(horaVenc)
      };

      if (modoPagamento === "AVISTA") {
        pedidoTmp.juros = 0;
        pedidoTmp.total = Number(valor.toFixed(2));
        pedidoTmp.numParcelas = 1;
        pedidoTmp.valorParcela = pedidoTmp.total;
        pedidoTmp.cronograma = calcularCronogramaParcelas(dataVenc, pedidoTmp.horaVencimento, 1, pedidoTmp.total, pedidoTmp.total);
        montarDetalhamento();
        mostrarPassoPag(4);
      } else {
        const jurosVal = Number(((valor * pedidoTmp.jurosPercentual) / 100).toFixed(2));
        const totalComJuros = Number((valor + jurosVal).toFixed(2));
        if (totalComJuros < 0.02) {
          erro.textContent = "Para parcelar, informe um valor total a partir de R$ 0,02.";
          document.getElementById("valorServico").focus();
          return;
        }
        montarOpcoesParcelas();
        mostrarPassoPag(3);
      }
    };

    function montarOpcoesParcelas() {
      const container = document.getElementById("opcoesParcelas");
      const jurosPct = Number(pedidoTmp.jurosPercentual ?? configEmpresaAtual.jurosPercentual ?? 100);
      const jurosVal = Number(((pedidoTmp.valor * jurosPct) / 100).toFixed(2));
      const totalComJuros = Number((pedidoTmp.valor + jurosVal).toFixed(2));
      const maxParc = Number(configEmpresaAtual.maxParcelas ?? 6);
      container.innerHTML = "";

      for (let i = 2; i <= maxParc; i++) {
        // Garante que cada parcela tenha pelo menos R$ 0,01
        if (totalComJuros < i * 0.01) continue;
        const parcela = Number((totalComJuros / i).toFixed(2));
        const cronoPrev = calcularCronogramaParcelas(
          pedidoTmp.dataPrimeiraParcela,
          pedidoTmp.horaVencimento,
          i,
          parcela,
          totalComJuros
        );
        const condicaoLabel = descreverCondicaoParcelas(cronoPrev, i, parcela);
        const ultData = somarMesesDataISO(pedidoTmp.dataPrimeiraParcela, i - 1);
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "w-full text-left rounded-2xl border border-slate-700 hover:border-sky-400 active:scale-[0.99] bg-slate-900/50 p-4 flex items-center justify-between gap-3 transition cursor-pointer";
        btn.innerHTML = `
          <div>
            <strong class="block text-base sm:text-lg text-slate-50">${escHtml(condicaoLabel)}</strong>
            <span class="block text-xs text-slate-400 mt-0.5">
              Total: ${escHtml(formatarReal(totalComJuros))} • 01º venc.: ${formatarDataBR(pedidoTmp.dataPrimeiraParcela)} às ${escHtml(pedidoTmp.horaVencimento)} • Última: ${formatarDataBR(ultData)}
            </span>
          </div>
          <span class="text-sky-400 font-bold text-sm shrink-0">Escolher ›</span>
        `;
        btn.onclick = () => {
          pedidoTmp.juros = jurosVal;
          pedidoTmp.total = totalComJuros;
          pedidoTmp.numParcelas = i;
          pedidoTmp.valorParcela = parcela;
          pedidoTmp.cronograma = cronoPrev;
          montarDetalhamento();
          mostrarPassoPag(4);
        };
        container.appendChild(btn);
      }
    }

    function montarDetalhamento() {
      const badge = document.getElementById("badgePassoDetalhe");
      badge.textContent = modoPagamento === "AVISTA"
        ? "Pagamento à Vista — Confirmação"
        : "Passo 04 — Confirmação";

      const linhasDatas = pedidoTmp.cronograma.map(p => `
        <div class="flex items-center justify-between py-2 border-b border-slate-800/70 last:border-0 text-xs sm:text-sm gap-2">
          <span class="text-slate-300">Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(pedidoTmp.numParcelas)}</span>
          <span class="text-right">
            <strong class="text-emerald-400 block">${escHtml(p.valorFormatado)}</strong>
            <span class="text-[11px] text-slate-400">${naoQuebrarDataHoraHtml(p.textoExtenso)}</span>
          </span>
        </div>
      `).join("");

      const box = document.getElementById("detalhamentoCompleto");
      const jurosPct = Number(pedidoTmp.jurosPercentual ?? 0);
      box.innerHTML = `
        <div class="space-y-1 text-slate-200">
          ${clienteAtual.idCliente ? `<div><strong>ID do cliente:</strong> <span class="font-mono text-emerald-300 font-bold">${escHtml(clienteAtual.idCliente)}</span></div>` : ""}
          <div><strong>Cliente:</strong> ${escHtml(clienteAtual.nome)}</div>
          <div><strong>E-mail:</strong> ${escHtml(clienteAtual.email)}</div>
          <div><strong>Endereço:</strong> ${formatarEnderecoHtml(clienteAtual.endereco, clienteAtual.enderecoDetalhes)}</div>
          <div><strong>Modalidade:</strong> ${modoPagamento === "AVISTA" ? "Pix à Vista (sem juros)" : `Pix Parcelado (${padZeroNumero(pedidoTmp.numParcelas)} parcelas)`}</div>
          <div><strong>Valor original:</strong> ${escHtml(formatarReal(pedidoTmp.valor))}</div>
          <div><strong>Juros aplicados:</strong> ${(modoPagamento === "AVISTA" || jurosPct === 0) ? "R$ 0,00 (sem juros)" : `${escHtml(formatarReal(pedidoTmp.juros))} (${padZeroNumero(jurosPct)}%)`}</div>
          <div class="text-base"><strong>Total final:</strong> <strong class="text-emerald-400">${escHtml(formatarReal(pedidoTmp.total))}</strong></div>
        </div>

        <div class="pt-3 mt-2 border-t border-sky-500/30">
          <strong class="block text-xs uppercase tracking-wider text-sky-300 mb-1">
            Calendário de vencimentos
          </strong>
          ${linhasDatas}
        </div>
      `;
    }

    window.confirmarDetalhamentoPag = () => {
      gerarTextoContratoFinal();
      document.getElementById("aceiteCheck").checked = false;
      document.getElementById("btnFinalizar").disabled = true;
      document.getElementById("labelAceite").textContent = modoPagamento === "AVISTA"
        ? "Li e aceito todos os termos do contrato acima. Ao finalizar, meu contrato em PDF será enviado por e-mail e abrirei o QR Code Pix."
        : "Li e aceito todos os termos do contrato acima. Ao finalizar, meu parcelamento e o contrato em PDF serão enviados por e-mail.";
      mostrarPassoPag(5);
    };

    window.aoAlternarAceite = (checkbox) => {
      const btn = document.getElementById("btnFinalizar");
      if (btn) btn.disabled = !checkbox?.checked;
    };

    function gerarTextoContratoFinal() {
      const agoraTexto = formatarDataHoraPorExtenso(new Date().toISOString());
      const ehAvista = modoPagamento === "AVISTA";
      const jurosPct = Number(pedidoTmp.jurosPercentual ?? 0);
      const condicaoTexto = descreverCondicaoParcelas(pedidoTmp.cronograma, pedidoTmp.numParcelas, pedidoTmp.valorParcela);
      const numParcFmt = padZeroNumero(pedidoTmp.numParcelas);
      const listaDatasTexto = pedidoTmp.cronograma
        .map(p => `- Parcela ${padZeroNumero(p.numero)} de ${numParcFmt}: ${p.valorFormatado} — vencimento limite no ${p.textoExtenso}`)
        .join("\n");

      const enderecoClienteExtenso = formatarEnderecoDetalhado(clienteAtual.endereco, clienteAtual.enderecoDetalhes);
      const idClienteLinha = clienteAtual.idCliente ? `\nID do cliente: ${clienteAtual.idCliente}` : "";
      const jurosLinhaParcelado = jurosPct > 0
        ? `${formatarRealSemNbsp(pedidoTmp.juros)} (${padZeroNumero(jurosPct)}%)`
        : "R$ 0,00 (sem juros)";

      const texto = ehAvista
        ? `CONTRATO DE PRESTAÇÃO DE SERVIÇOS — PAGAMENTO À VISTA
DATA DE EMISSÃO: ${agoraTexto}

1. DAS PARTES
PRESTADOR: ${EMPRESA_INFO.responsavel}, inscrito no Cadastro Nacional da Pessoa Jurídica (CNPJ): ${EMPRESA_INFO.cnpj}, no ramo de ${EMPRESA_INFO.ramo}, estabelecido em ${EMPRESA_INFO.endereco}.
CONTRATANTE: ${clienteAtual.nome}, Cadastro de Pessoas Físicas (CPF): ${clienteAtual.cpf}, Telefone: ${clienteAtual.telefone}, E-mail: ${clienteAtual.email}${idClienteLinha}, residente/estabelecido em ${enderecoClienteExtenso}.

2. DO PREÇO E CONDIÇÕES DE PAGAMENTO
Modalidade contratada: Pagamento à Vista via Pix (sem juros).
Valor original: ${formatarRealSemNbsp(pedidoTmp.valor)}.
Juros aplicados: R$ 0,00 (sem juros).
Valor total final: ${formatarRealSemNbsp(pedidoTmp.total)}.
Chave Pix oficial: ${PIX_EMPRESA.chaveExibicao}.

3. CRONOGRAMA DE VENCIMENTO
${listaDatasTexto}

4. EXECUÇÃO E COMPROVAÇÃO
Após efetuar o pagamento via Pix, o CONTRATANTE deverá encaminhar o comprovante utilizando a opção "Enviar Comprovante" do aplicativo ou diretamente para o PRESTADOR, vinculando ao contrato registrado na nuvem.

5. CONFERÊNCIA DOS DADOS E ACEITE ELETRÔNICO
As partes confirmam que todos os dados pessoais, endereço completo, valores e data/horário limite de vencimento estão corretos. O aceite eletrônico realizado neste aplicativo tem validade jurídica nos termos da Medida Provisória número 2.200-2 de 2001, dispensando assinatura manuscrita e sendo validado por código criptográfico de verificação (SHA-256).

6. FORO
Para dirimir eventuais dúvidas, fica eleito o foro da ${EMPRESA_INFO.foro}, observadas as normas de proteção previstas no Código de Defesa do Consumidor quando aplicáveis.

${EMPRESA_INFO.cidadeEstado}, ${agoraTexto}.

${EMPRESA_INFO.responsavel} — PRESTADOR
${clienteAtual.nome} — CONTRATANTE (ACEITE ELETRÔNICO CONFIRMADO)`
        : `CONTRATO DE PRESTAÇÃO DE SERVIÇOS — PAGAMENTO PARCELADO
DATA DE EMISSÃO: ${agoraTexto}

1. DAS PARTES
PRESTADOR: ${EMPRESA_INFO.responsavel}, inscrito no Cadastro Nacional da Pessoa Jurídica (CNPJ): ${EMPRESA_INFO.cnpj}, no ramo de ${EMPRESA_INFO.ramo}, estabelecido em ${EMPRESA_INFO.endereco}.
CONTRATANTE: ${clienteAtual.nome}, Cadastro de Pessoas Físicas (CPF): ${clienteAtual.cpf}, Telefone: ${clienteAtual.telefone}, E-mail: ${clienteAtual.email}${idClienteLinha}, residente/estabelecido em ${enderecoClienteExtenso}.

2. DO PREÇO E CONDIÇÕES DE PARCELAMENTO
Modalidade contratada: Pagamento Parcelado via Pix.
Valor original: ${formatarRealSemNbsp(pedidoTmp.valor)}.
Juros aplicados sobre o parcelamento: ${jurosLinhaParcelado}.
Valor total final: ${formatarRealSemNbsp(pedidoTmp.total)}.
Condição escolhida: ${condicaoTexto}.
Chave Pix oficial: ${PIX_EMPRESA.chaveExibicao}.

3. CRONOGRAMA DETALHADO DE VENCIMENTOS (DATAS E HORÁRIOS LIMITES)
${listaDatasTexto}

4. OBRIGAÇÕES E ATRASOS
O CONTRATANTE compromete-se a efetuar o pagamento de cada parcela via Pix até a data e o horário limite especificados acima e enviar o comprovante através da opção "Enviar Comprovante" no aplicativo. O atraso no pagamento de qualquer parcela poderá sujeitar o débito às medidas legais de cobrança, atualização e encargos cabíveis.

5. CONFERÊNCIA DOS DADOS E ACEITE ELETRÔNICO
O CONTRATANTE declara ter lido integralmente e conferido todas as cláusulas, valores, juros, quantidade de parcelas, datas e horários de vencimento. O aceite eletrônico neste aplicativo possui validade jurídica nos termos da Medida Provisória número 2.200-2 de 2001, dispensando assinatura manuscrita, ficando registrado com data, hora, identificação do dispositivo e código criptográfico de verificação (SHA-256).

6. FORO
Para dirimir eventuais dúvidas, fica eleito o foro da ${EMPRESA_INFO.foro}, observadas as normas de proteção previstas no Código de Defesa do Consumidor quando aplicáveis.

${EMPRESA_INFO.cidadeEstado}, ${agoraTexto}.

${EMPRESA_INFO.responsavel} — PRESTADOR
${clienteAtual.nome} — CONTRATANTE (ACEITE ELETRÔNICO CONFIRMADO)`;

      document.getElementById("textoContrato").textContent = texto;
      pedidoTmp.textoContrato = texto;
    }

    function exibirTelaConfirmacaoParcelamento(clienteObj, contratoObj) {
      const box = document.getElementById("resumoContratoConfirmado");
      const linhasParc = (contratoObj.cronograma || []).map(p => `
        <div class="flex items-center justify-between py-2 border-b border-slate-800/70 last:border-0 text-xs sm:text-sm gap-2">
          <span class="text-slate-300">Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(contratoObj.numParcelas)}</span>
          <span class="text-right">
            <strong class="text-emerald-400 block">${escHtml(p.valorFormatado || formatarRealSemNbsp(p.valor))}</strong>
            <span class="text-[11px] text-slate-400">${naoQuebrarDataHoraHtml(p.textoExtenso || `dia ${formatarDataBR(p.vencimento)} às ${normalizarHora(p.horaVencimento || "23:59")}`)}</span>
          </span>
        </div>
      `).join("");

      box.innerHTML = `
        <div class="space-y-1 text-slate-200">
          ${clienteObj.idCliente ? `<div><strong>ID do cliente:</strong> <span class="font-mono text-emerald-300 font-bold">${escHtml(clienteObj.idCliente)}</span></div>` : ""}
          <div><strong>Cliente:</strong> ${escHtml(clienteObj.nome)}</div>
          <div><strong>E-mail:</strong> ${escHtml(clienteObj.email)}</div>
          <div><strong>Endereço:</strong> ${formatarEnderecoHtml(clienteObj.endereco, clienteObj.enderecoDetalhes)}</div>
          <div><strong>Modalidade:</strong> Pix Parcelado (${padZeroNumero(contratoObj.numParcelas)} parcelas)</div>
          <div><strong>Valor original:</strong> ${escHtml(formatarReal(contratoObj.valorOriginal))}</div>
          <div><strong>Total final:</strong> <strong class="text-emerald-400">${escHtml(formatarReal(contratoObj.total))}</strong></div>
          <div><strong>Aceito em:</strong> ${naoQuebrarDataHoraHtml(contratoObj.aceitoEmTexto)}</div>
        </div>
        <div class="pt-3 mt-2 border-t border-sky-500/30">
          <strong class="block text-xs uppercase tracking-wider text-sky-300 mb-1">
            Calendário de vencimentos registrado
          </strong>
          ${linhasParc}
        </div>
      `;

      mostrarTela("telaContratoConfirmado");
    }

    window.abrirPixDaPrimeiraParcela = () => {
      if (!ultimoContratoSessao) return;
      const { cliente, contrato } = ultimoContratoSessao;
      const primeira = (contrato.cronograma || [])[0] || null;
      const valor = primeira ? Number(primeira.valor) : Number(contrato.valorParcela || 0);

      abrirTelaPix({
        titulo: `Pix — Parcela 01 de ${padZeroNumero(contrato.numParcelas)}`,
        subtitulo: "Escaneie o QR Code ou copie o código ou chave abaixo para pagar a 01ª parcela.",
        valor,
        descricao: `Parcela 01 de ${padZeroNumero(contrato.numParcelas)} — ${cliente.nome}`,
        vencimentoTexto: primeira ? primeira.textoExtenso : `dia ${formatarDataBR(contrato.dataPrimeiraParcela)} às ${contrato.horaVencimento}`,
        txid: `${cliente.idCliente || "MMO"}P1${String(contrato.idContrato || "").slice(-6)}`,
        cliente,
        contratoId: contrato.idContrato,
        parcelaNumero: 1,
        numParcelas: Number(contrato.numParcelas || 1),
        mostrarAcoesContrato: true,
        retorno: "TELA_CONTRATO_CONFIRMADO"
      });
    };

    window.salvarContratoFinal = async () => {
      if (salvandoContrato) return;
      if (!document.getElementById("aceiteCheck").checked) return;

      const btn = document.getElementById("btnFinalizar");
      salvandoContrato = true;
      btn.disabled = true;
      btn.textContent = "Salvando contrato na nuvem...";

      try {
        const agoraISO = new Date().toISOString();
        const agoraTexto = formatarDataHoraPorExtenso(agoraISO);
        const hashContrato = await sha256(pedidoTmp.textoContrato);
        const idxKey = chaveEmail(clienteAtual.email);
        const idContrato = gerarIdContratoUnico(modoPagamento);

        const identidade = await garantirIdClienteEPasta(clienteAtual);
        const idCliente = identidade.idCliente;
        const pasta = identidade.pasta;
        clienteAtual.idCliente = idCliente;
        clienteAtual.pasta = pasta;

        const enderecoAtualizado = formatarEnderecoDetalhado(clienteAtual.endereco, clienteAtual.enderecoDetalhes);
        clienteAtual.endereco = enderecoAtualizado;

        const historico = {
          idContrato,
          idCliente,
          criadoEm: agoraISO,
          criadoEmTexto: agoraTexto,
          formaPagamento: modoPagamento === "AVISTA" ? "PIX_AVISTA" : "PIX_PARCELADO",
          descricao: pedidoTmp.descricao,
          descricaoServico: "",
          valorOriginal: Number(pedidoTmp.valor.toFixed(2)),
          juros: Number(pedidoTmp.juros.toFixed(2)),
          jurosPercentual: Number(pedidoTmp.jurosPercentual ?? 0),
          total: Number(pedidoTmp.total.toFixed(2)),
          numParcelas: pedidoTmp.numParcelas,
          valorParcela: Number(pedidoTmp.valorParcela.toFixed(2)),
          dataPrimeiraParcela: pedidoTmp.dataPrimeiraParcela,
          horaVencimento: pedidoTmp.horaVencimento,
          chavePix: PIX_EMPRESA.chaveExibicao,
          parcelas: {}
        };

        pedidoTmp.cronograma.forEach(p => {
          historico.parcelas[String(p.numero)] = {
            numero: p.numero,
            valor: p.valor,
            valorFormatado: p.valorFormatado,
            vencimento: p.vencimento,
            horaVencimento: p.horaVencimento,
            vencimentoISO: p.vencimentoISO,
            textoExtenso: p.textoExtenso,
            status: "PENDENTE",
            pago: false,
            pagoEm: ""
          };
        });

        const contratoObj = {
          idContrato,
          idCliente,
          aceito: true,
          aceitoEm: agoraISO,
          aceitoEmTexto: agoraTexto,
          hashContrato,
          dispositivo: navigator.userAgent,
          formaPagamento: modoPagamento === "AVISTA" ? "PIX_AVISTA" : "PIX_PARCELADO",
          descricao: pedidoTmp.descricao,
          descricaoServico: "",
          valorOriginal: historico.valorOriginal,
          juros: historico.juros,
          jurosPercentual: historico.jurosPercentual,
          total: historico.total,
          numParcelas: pedidoTmp.numParcelas,
          valorParcela: historico.valorParcela,
          dataPrimeiraParcela: pedidoTmp.dataPrimeiraParcela,
          horaVencimento: pedidoTmp.horaVencimento,
          chavePix: PIX_EMPRESA.chaveExibicao,
          cronograma: pedidoTmp.cronograma,
          texto: pedidoTmp.textoContrato
        };

        const cadastroParaSalvar = {
          idCliente,
          nome: clienteAtual.nome,
          cpf: clienteAtual.cpf,
          telefone: clienteAtual.telefone,
          email: clienteAtual.email,
          endereco: enderecoAtualizado,
          enderecoDetalhes: clienteAtual.enderecoDetalhes || null,
          cadastradoEm: clienteAtual.cadastradoEm || agoraISO,
          atualizadoEm: agoraISO,
          atualizadoEmTexto: agoraTexto
        };

        await set(ref(db, `${RAIZ}/${pasta}/cadastro`), cadastroParaSalvar);
        await set(ref(db, `${RAIZ}/${pasta}/contratos/${idContrato}/historico`), historico);
        await set(ref(db, `${RAIZ}/${pasta}/contratos/${idContrato}/contrato`), contratoObj);
        await set(ref(db, `${EMAILS_INDEX}/${idxKey}`), { email: clienteAtual.email, pasta, idCliente, atualizadoEm: agoraISO });
        await set(ref(db, `${INDICE_EMAIL}/${idxKey}`), { email: clienteAtual.email, pasta, idCliente, atualizadoEm: agoraISO });
        await set(ref(db, `${IDS_CLIENTES}/${idCliente}`), { email: clienteAtual.email, pasta, nome: clienteAtual.nome, atualizadoEm: agoraISO });

        ultimoContratoSessao = {
          cliente: { ...cadastroParaSalvar, pasta },
          contrato: contratoObj,
          emailStatus: "enviando",
          emailMensagem: ""
        };
        salvarUltimoClienteLocal(ultimoContratoSessao.cliente);

        if (modoPagamento === "AVISTA") {
          abrirTelaPix({
            titulo: "Pix — Pagamento à Vista",
            subtitulo: "Contrato aceito e salvo! Escaneie o QR Code ou copie o código ou chave abaixo para pagar.",
            valor: contratoObj.total,
            descricao: `${contratoObj.descricao} — ${clienteAtual.nome}`,
            vencimentoTexto: pedidoTmp.cronograma[0]?.textoExtenso || `dia ${formatarDataBR(pedidoTmp.dataPrimeiraParcela)} às ${pedidoTmp.horaVencimento}`,
            txid: `${idCliente}AV${String(idContrato).slice(-6)}`,
            cliente: ultimoContratoSessao.cliente,
            contratoId: idContrato,
            parcelaNumero: 1,
            numParcelas: 1,
            mostrarAcoesContrato: true,
            retorno: "MENU"
          });
          dispararEnvioContratoEmSegundoPlano(ultimoContratoSessao.cliente, contratoObj, "AVISTA");
        } else {
          exibirTelaConfirmacaoParcelamento(ultimoContratoSessao.cliente, contratoObj);
          dispararEnvioContratoEmSegundoPlano(ultimoContratoSessao.cliente, contratoObj, "PARCELADO");
        }
      } catch (e) {
        mostrarToast("Erro ao salvar na nuvem: " + (e?.message || "tente novamente."), "erro");
      } finally {
        salvandoContrato = false;
        btn.disabled = !document.getElementById("aceiteCheck").checked;
        btn.textContent = "✅ Aceitar e Finalizar";
      }
    };

    // ================= TELA 04: PÁGINA FIXA DO PIX DA EMPRESA =================
    window.abrirPixEmpresaFixo = () => {
      let retorno = "MENU";
      if (telaAtual === "telaContrato" && passoContratoAtual === "PARCELAS") {
        retorno = "TELA_CONTRATO_PARCELAS";
      } else if (telaAtual === "telaContratoConfirmado") {
        retorno = "TELA_CONTRATO_CONFIRMADO";
      }

      abrirTelaPix({
        titulo: "Pix Oficial da Empresa",
        subtitulo: "Escaneie o QR Code ou copie o código ou chave abaixo para pagar.",
        valor: 0,
        descricao: "Pagamento direto para marcondes mão na obra",
        vencimentoTexto: "",
        txid: "MMOPAG",
        cliente: clienteAtual || null,
        mostrarAcoesContrato: false,
        retorno
      });
    };

    function abrirTelaPix({
      titulo,
      subtitulo,
      valor = 0,
      descricao = "",
      vencimentoTexto = "",
      txid = "MMOPAG",
      cliente = null,
      contratoId = "",
      parcelaNumero = 0,
      numParcelas = 0,
      mostrarAcoesContrato = false,
      retorno = "MENU"
    }) {
      retornoAntesPix = retorno || "MENU";
      contextoPixAtual = {
        titulo,
        valor: Number(valor || 0),
        descricao,
        vencimentoTexto,
        txid,
        cliente: cliente || null,
        contratoId,
        parcelaNumero,
        numParcelas
      };

      document.getElementById("tituloTelaPix").textContent = titulo || "💠 Pagamento via Pix";
      document.getElementById("subtituloTelaPix").textContent = subtitulo || "Escaneie o QR Code ou copie o código ou chave abaixo para pagar.";

      const boxStatusContrato = document.getElementById("pixStatusContratoEmail");
      const btnBaixarContrato = document.getElementById("btnPixBaixarContrato");
      const btnReenviarContrato = document.getElementById("btnPixReenviarContrato");

      if (mostrarAcoesContrato && ultimoContratoSessao) {
        alternarVisibilidadeFlex(btnBaixarContrato, true);
        atualizarCardStatusEmailContrato(
          "pixStatusContratoEmail",
          "btnPixReenviarContrato",
          {
            estado: ultimoContratoSessao.emailStatus || "enviando",
            mensagem: ultimoContratoSessao.emailMensagem || ""
          },
          ultimoContratoSessao.cliente.email
        );
      } else {
        boxStatusContrato.classList.add("hidden");
        alternarVisibilidadeFlex(btnBaixarContrato, false);
        btnReenviarContrato.classList.add("hidden");
      }

      const resumo = document.getElementById("pixResumoValores");
      if (valor > 0) {
        resumo.innerHTML = `
          ${cliente?.idCliente ? `<div class="text-xs text-slate-300"><strong>ID do cliente:</strong> <span class="font-mono text-emerald-300 font-bold">${escHtml(cliente.idCliente)}</span></div>` : ""}
          <div><strong>Valor a pagar:</strong> <strong class="text-emerald-400 text-lg">${escHtml(formatarReal(valor))}</strong></div>
          ${descricao ? `<div class="text-slate-300 text-xs sm:text-sm">${escHtml(descricao)}</div>` : ""}
          ${vencimentoTexto ? `<div class="text-amber-300 text-xs sm:text-sm font-semibold">Vencimento limite: ${naoQuebrarDataHoraHtml(vencimentoTexto)}</div>` : ""}
        `;
        resumo.classList.remove("hidden");
      } else {
        resumo.innerHTML = `
          <div class="text-slate-200 text-center text-xs sm:text-sm">
            Use o QR Code ou a chave abaixo para pagar qualquer valor diretamente para <strong>marcondes mão na obra</strong>.
          </div>
        `;
        resumo.classList.remove("hidden");
      }

      renderizarQrCodePixAtual();

      const btnQr = document.getElementById("btnCopiarQr");
      btnQr.innerHTML = `<span>📋</span><span>Copiar QR Code (Pix Copia e Cola)</span>`;
      const btnChave = document.getElementById("btnCopiarChave");
      btnChave.innerHTML = `<span>🔑</span><span>Copiar Chave Pix (${escHtml(PIX_EMPRESA.chaveExibicao)})</span>`;

      mostrarTela("telaPix");
    }

    window.copiarQrCodePix = async () => {
      if (!payloadPixAtual) {
        payloadPixAtual = montarPayloadPix({ valor: 0, txid: "MMOPAG" });
      }
      const ok = await copiarTextoSeguroAsync(payloadPixAtual);
      const btn = document.getElementById("btnCopiarQr");
      clearTimeout(timerCopiarQr);
      if (ok) {
        btn.innerHTML = `<span>✅</span><span>QR Code copiado! Cole no seu banco</span>`;
        mostrarToast("Código Pix Copia e Cola copiado!", "sucesso");
        timerCopiarQr = setTimeout(() => {
          btn.innerHTML = `<span>📋</span><span>Copiar QR Code (Pix Copia e Cola)</span>`;
        }, 3000);
      } else {
        mostrarToast("Não foi possível copiar automaticamente.", "erro");
      }
    };

    window.copiarChavePixEmpresa = async () => {
      const ok = await copiarTextoSeguroAsync(PIX_EMPRESA.chaveExibicao);
      const btn = document.getElementById("btnCopiarChave");
      clearTimeout(timerCopiarChave);
      if (ok) {
        btn.innerHTML = `<span>✅</span><span>Chave Pix copiada (${escHtml(PIX_EMPRESA.chaveExibicao)})!</span>`;
        mostrarToast("Chave Pix da empresa copiada!", "sucesso");
        timerCopiarChave = setTimeout(() => {
          btn.innerHTML = `<span>🔑</span><span>Copiar Chave Pix (${escHtml(PIX_EMPRESA.chaveExibicao)})</span>`;
        }, 3000);
      } else {
        mostrarToast("Não foi possível copiar automaticamente.", "erro");
      }
    };

    // ================= TELA 05: CONTRATO / HISTÓRICO =================
    window.iniciarContrato = () => {
      contratosListaAtual = [];
      contratoAbertoMeta = null;
      contratoHistoricoDados = null;
      emailBuscaContratoAtual = "";
      document.getElementById("buscaEmailContrato").value = "";
      document.getElementById("erroConBusca").textContent = "";

      const btn = document.getElementById("btnBuscarContratos");
      btn.disabled = false;
      btn.textContent = "Buscar Contratos →";

      atualizarAtalhoUltimoCliente("conAtalhoUltimoCliente", "conUltimoNome", "conUltimoEmail");

      mostrarTela("telaContrato");
      mostrarPassoContrato("BUSCA");
    };

    function mostrarPassoContrato(passo) {
      passoContratoAtual = passo;
      const mapa = {
        BUSCA: "conPassoBusca",
        LISTA: "conPassoLista",
        OPCOES: "conPassoOpcoes",
        PARCELAS: "conPassoParcelas",
        TEXTO_CONTRATO: "conPassoTextoContrato"
      };
      Object.values(mapa).forEach(id => document.getElementById(id).classList.add("hidden"));
      document.getElementById(mapa[passo]).classList.remove("hidden");
      rolarParaTopo();
    }

    window.irCadastroContrato = () => {
      const emailDigitado = document.getElementById("buscaEmailContrato").value.trim().toLowerCase();
      abrirCadastro("CONTRATO", validarEmail(emailDigitado) ? emailDigitado : "", null);
    };

    window.buscarContratosPorEmail = async () => {
      const email = document.getElementById("buscaEmailContrato").value.trim().toLowerCase();
      const erro = document.getElementById("erroConBusca");
      const btn = document.getElementById("btnBuscarContratos");

      if (!validarEmail(email)) {
        erro.textContent = "Digite um e-mail válido.";
        return;
      }

      erro.textContent = "";
      btn.disabled = true;
      btn.textContent = "Buscando na nuvem...";

      try {
        emailBuscaContratoAtual = email;
        const lista = await buscarContratosNaNuvemPorEmail(email);

        if (lista.length === 0) {
          const cli = await buscarClienteNoBanco(email);
          if (cli) {
            salvarUltimoClienteLocal(cli);
            erro.textContent = "Encontramos seu cadastro na nuvem, mas ainda não há contratos ou pagamentos registrados neste e-mail.";
          } else {
            erro.textContent = "Nenhum contrato encontrado para este e-mail. Confira a digitação ou faça seu cadastro.";
          }
          return;
        }

        contratosListaAtual = lista;
        if (lista[0]?.cadastro) {
          salvarUltimoClienteLocal({ ...lista[0].cadastro, pasta: lista[0].pasta });
        }
        if (lista.length === 1) {
          selecionarContratoDaLista(0);
        } else {
          renderizarListaContratosEmail();
          mostrarPassoContrato("LISTA");
        }
      } catch (e) {
        erro.textContent = "Erro ao buscar contratos na nuvem: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "Buscar Contratos →";
      }
    };

    function renderizarListaContratosEmail() {
      const qtd = contratosListaAtual.length;
      document.getElementById("conSubtituloLista").textContent =
        `E-mail: ${emailBuscaContratoAtual} — ${padZeroNumero(qtd)} ${qtd === 1 ? "contrato encontrado" : "contratos encontrados"}.`;
      const wrap = document.getElementById("listaContratosEmail");
      wrap.innerHTML = "";

      contratosListaAtual.forEach((item, idx) => {
        const h = item.historico || {};
        const c = item.contrato || {};
        const ehAvista = h.formaPagamento === "PIX_AVISTA" || c.formaPagamento === "PIX_AVISTA";
        const total = h.total || c.total || 0;
        const desc = c.descricaoServico || h.descricaoServico || h.descricao || (ehAvista ? "Pagamento à Vista" : "Pagamento Parcelado");
        const aceitoTxt = c.aceitoEmTexto || h.criadoEmTexto || "Data não informada";

        const parcArr = h.parcelas ? Object.values(h.parcelas) : [];
        const pagas = parcArr.filter(p => p.pago || p.status === "PAGA").length;
        const totalP = parcArr.length || h.numParcelas || 1;
        const statusResumo = pagas >= totalP && totalP > 0 ? "Quitado" : `${padZeroNumero(pagas)} de ${padZeroNumero(totalP)} pagas`;

        const card = document.createElement("button");
        card.type = "button";
        card.className = "w-full text-left rounded-2xl border border-slate-700 hover:border-amber-400 active:scale-[0.99] bg-slate-900/50 p-4 flex items-center justify-between gap-3 transition cursor-pointer";
        card.innerHTML = `
          <div class="min-w-0">
            <span class="inline-block text-[10px] font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full mb-1.5 ${ehAvista ? "bg-emerald-500/20 text-emerald-300" : "bg-sky-500/20 text-sky-300"}">
              ${ehAvista ? "À Vista" : `Parcelado (${padZeroNumero(totalP)} parcelas)`} • ${escHtml(statusResumo)}
            </span>
            <strong class="block text-sm sm:text-base text-slate-50 truncate">${escHtml(desc)}</strong>
            <small class="block text-xs text-slate-400 mt-0.5">${escHtml(formatarReal(total))} • ${naoQuebrarDataHoraHtml(aceitoTxt)}</small>
          </div>
          <span class="text-slate-500 text-2xl font-light pr-1 shrink-0">›</span>
        `;
        card.onclick = () => selecionarContratoDaLista(idx);
        wrap.appendChild(card);
      });
    }

    function selecionarContratoDaLista(index) {
      const item = contratosListaAtual[index];
      if (!item) return;

      contratoAbertoMeta = item;
      contratoHistoricoDados = item;

      const cad = item.cadastro || {};
      const h = item.historico || {};
      const c = item.contrato || {};
      const ehAvista = h.formaPagamento === "PIX_AVISTA" || c.formaPagamento === "PIX_AVISTA";
      const total = h.total || c.total || 0;
      const desc = c.descricaoServico || h.descricaoServico || h.descricao || (ehAvista ? "Pagamento à Vista" : "Pagamento Parcelado");

      document.getElementById("conResumoOpcoes").innerHTML = `
        <span class="inline-block bg-amber-500/20 text-amber-300 border border-amber-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full mb-1">
          Contrato selecionado
        </span>
        <h2 class="text-xl font-extrabold text-slate-50">📋 ${escHtml(cad.nome || "Cliente")}</h2>
        <p class="text-xs sm:text-sm text-slate-400 leading-relaxed">
          ${cad.idCliente ? `ID: <strong class="font-mono text-emerald-300">${escHtml(cad.idCliente)}</strong> • ` : ""}
          ${escHtml(desc)}<br />
          ${ehAvista ? "Pagamento à Vista" : `Parcelado (${padZeroNumero(h.numParcelas || 1)} parcelas)`} • Total: <strong class="text-emerald-400">${escHtml(formatarReal(total))}</strong><br />
          E-mail: ${escHtml(cad.email || emailBuscaContratoAtual)}
        </p>
      `;

      mostrarPassoContrato("OPCOES");
    }

    window.abrirAbaContrato = (aba) => {
      if (!contratoHistoricoDados) return;
      if (aba === "PARCELAS") {
        renderizarParcelasContrato();
        mostrarPassoContrato("PARCELAS");
      } else {
        renderizarTextoContratoCompleto();
        mostrarPassoContrato("TEXTO_CONTRATO");
      }
    };

    function renderizarParcelasContrato() {
      const container = document.getElementById("conPassoParcelas");
      const cad = contratoHistoricoDados.cadastro || {};
      const h = contratoHistoricoDados.historico || {};
      const c = contratoHistoricoDados.contrato || {};
      const parcelasObj = h.parcelas || {};
      const chaves = Object.keys(parcelasObj).sort((a, b) => Number(a) - Number(b));
      const agora = Date.now();
      const totalParcNum = Number(h.numParcelas || chaves.length || 1);

      let qtdPagas = 0;
      let qtdAtraso = 0;
      let qtdPendentes = 0;

      const htmlPendentes = [];
      const htmlPagas = [];

      chaves.forEach(k => {
        const p = parcelasObj[k];
        const ehPaga = p.pago === true || p.status === "PAGA";
        const horaP = normalizarHora(p.horaVencimento || h.horaVencimento || "23:59");
        const dtVenc = p.vencimentoISO ? new Date(p.vencimentoISO) : montarDataLocal(p.vencimento, horaP);
        const emAtraso = !ehPaga && !isNaN(dtVenc.getTime()) && dtVenc.getTime() < agora;
        const vencTxt = p.textoExtenso || `dia ${formatarDataBR(p.vencimento)} às ${horaP}`;

        if (ehPaga) {
          qtdPagas++;
          const pagoTxt = p.pagoEm ? formatarDataHoraPorExtenso(p.pagoEm) : "data registrada";
          htmlPagas.push(`
            <div class="rounded-xl border border-emerald-500/40 bg-emerald-950/25 p-3.5 text-xs sm:text-sm space-y-1">
              <div class="flex items-center justify-between gap-2">
                <strong class="text-slate-100">Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(totalParcNum)}</strong>
                <span class="bg-emerald-600/25 text-emerald-300 text-[11px] font-bold px-2.5 py-0.5 rounded-full">✅ Paga</span>
              </div>
              <div class="text-slate-300">Valor pago: <strong class="text-emerald-400">${escHtml(p.valorFormatado || formatarRealSemNbsp(p.valor))}</strong></div>
              <div class="text-slate-400 text-xs">Vencimento original: ${naoQuebrarDataHoraHtml(vencTxt)}</div>
              <div class="text-emerald-300 text-xs">Quitada em: ${naoQuebrarDataHoraHtml(pagoTxt)}</div>
            </div>
          `);
        } else {
          if (emAtraso) qtdAtraso++;
          else qtdPendentes++;

          htmlPendentes.push(`
            <div class="rounded-xl border ${emAtraso ? "border-rose-500/50 bg-rose-950/20" : "border-amber-500/40 bg-amber-950/15"} p-3.5 text-xs sm:text-sm space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <strong class="text-slate-100">Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(totalParcNum)}</strong>
                <span class="${emAtraso ? "bg-rose-600/25 text-rose-300" : "bg-amber-600/25 text-amber-300"} text-[11px] font-bold px-2.5 py-0.5 rounded-full">
                  ${emAtraso ? "⚠️ Em atraso" : "⏳ Pendente"}
                </span>
              </div>
              <div class="text-slate-200">Valor: <strong class="text-emerald-400">${escHtml(p.valorFormatado || formatarRealSemNbsp(p.valor))}</strong></div>
              <div class="text-xs ${emAtraso ? "text-rose-300 font-semibold" : "text-slate-300"}">Vence limite no ${naoQuebrarDataHoraHtml(vencTxt)}</div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <button
                  type="button"
                  onclick="pagarParcelaPix('${escHtml(k)}')"
                  class="w-full py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.99] text-white font-bold text-xs sm:text-sm transition cursor-pointer"
                >
                  💠 Pagar via Pix
                </button>
                <button
                  type="button"
                  onclick="enviarComprovanteDaParcela('${escHtml(k)}')"
                  class="w-full py-2.5 px-3 rounded-xl border border-teal-500/50 bg-teal-500/10 hover:bg-teal-500/20 active:scale-[0.99] text-teal-300 font-bold text-xs sm:text-sm transition cursor-pointer"
                >
                  📎 Enviar comprovante
                </button>
              </div>
            </div>
          `);
        }
      });

      const pctProgresso = totalParcNum > 0 ? Math.round((qtdPagas / totalParcNum) * 100) : 0;

      container.innerHTML = `
        <div class="space-y-1.5">
          <span class="inline-block bg-emerald-500/20 text-emerald-300 border border-emerald-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full">
            Parcelas e Pagamentos
          </span>
          <h2 class="text-xl font-extrabold text-slate-50">📆 ${escHtml(cad.nome || "Cliente")}</h2>
          <p class="text-xs text-slate-400">
            ${cad.idCliente ? `ID: <strong class="font-mono text-emerald-300">${escHtml(cad.idCliente)}</strong> • ` : ""}
            Total: <strong class="text-emerald-400">${escHtml(formatarReal(h.total || c.total || 0))}</strong>
          </p>
        </div>

        <div class="rounded-xl border border-slate-800 bg-slate-900/50 p-3.5 space-y-2">
          <div class="flex items-center justify-between text-xs">
            <span class="text-slate-300 font-semibold">Progresso de quitação</span>
            <strong class="text-emerald-400">${padZeroNumero(qtdPagas)} de ${padZeroNumero(totalParcNum)} pagas (${pctProgresso}%)</strong>
          </div>
          <div class="w-full h-2.5 rounded-full bg-slate-800 overflow-hidden">
            <div class="h-full bg-emerald-500 transition-all" style="width:${pctProgresso}%"></div>
          </div>
        </div>

        <div class="grid grid-cols-3 gap-2 text-center">
          <div class="rounded-xl border border-emerald-500/30 bg-emerald-950/20 p-2.5">
            <strong class="block text-lg font-extrabold text-emerald-400">${padZeroNumero(qtdPagas)}</strong>
            <span class="text-[11px] text-slate-300">Pagas</span>
          </div>
          <div class="rounded-xl border border-amber-500/30 bg-amber-950/15 p-2.5">
            <strong class="block text-lg font-extrabold text-amber-300">${padZeroNumero(qtdPendentes)}</strong>
            <span class="text-[11px] text-slate-300">A vencer</span>
          </div>
          <div class="rounded-xl border border-rose-500/30 bg-rose-950/20 p-2.5">
            <strong class="block text-lg font-extrabold text-rose-400">${padZeroNumero(qtdAtraso)}</strong>
            <span class="text-[11px] text-slate-300">Em atraso</span>
          </div>
        </div>

        <div class="space-y-2.5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-sky-400">Parcelas em aberto / atrasadas</h3>
          ${htmlPendentes.length ? htmlPendentes.join("") : `<div class="rounded-xl border border-emerald-500/30 bg-emerald-950/20 p-4 text-sm text-emerald-300 font-semibold text-center">🎉 Todas as parcelas deste contrato estão pagas!</div>`}
        </div>

        <div class="space-y-2.5 pt-2">
          <h3 class="text-xs font-bold uppercase tracking-wider text-emerald-400">Histórico de pagamentos realizados</h3>
          ${htmlPagas.length ? htmlPagas.join("") : `<p class="text-xs text-slate-400">Nenhum pagamento confirmado até o momento.</p>`}
        </div>
      `;
    }

    function renderizarTextoContratoCompleto() {
      const container = document.getElementById("conPassoTextoContrato");
      const cad = contratoHistoricoDados.cadastro || {};
      const c = contratoHistoricoDados.contrato || {};
      const texto = c.texto || "Texto do contrato não encontrado.";
      const dataAceite = c.aceitoEmTexto || formatarDataHoraPorExtenso(c.aceitoEm);

      container.innerHTML = `
        <div class="space-y-1">
          <span class="inline-block bg-sky-500/20 text-sky-300 border border-sky-500/30 text-[11px] font-bold px-3 py-0.5 rounded-full">
            Contrato Completo
          </span>
          <h2 class="text-xl font-extrabold text-slate-50">📄 Termos aceitos</h2>
          <p class="text-xs text-slate-400 leading-relaxed">
            ${cad.idCliente ? `ID: <strong class="font-mono text-emerald-300">${escHtml(cad.idCliente)}</strong> • ` : ""}
            Cliente: ${escHtml(cad.nome || "-")} • Aceito no ${naoQuebrarDataHoraHtml(dataAceite)}
          </p>
        </div>

        <button
          type="button"
          onclick="baixarPdfContratoHistorico()"
          class="w-full py-3.5 px-4 rounded-xl bg-sky-600 hover:bg-sky-500 active:scale-[0.99] text-white font-bold text-sm transition cursor-pointer flex items-center justify-center gap-2"
        >
          <span>📥</span>
          <span>Baixar 2ª Via do Contrato em PDF</span>
        </button>

        <div class="w-full max-h-[60vh] overflow-y-auto bg-slate-900/70 border border-slate-700 rounded-xl p-4 text-xs sm:text-sm leading-relaxed text-slate-200 whitespace-pre-wrap">${escHtml(texto)}</div>
      `;
    }

    window.baixarPdfContratoHistorico = async () => {
      if (!contratoHistoricoDados) return;
      try {
        const cad = contratoHistoricoDados.cadastro || {};
        const h = contratoHistoricoDados.historico || {};
        const c = contratoHistoricoDados.contrato || {};

        const cronograma = Array.isArray(c.cronograma) && c.cronograma.length > 0
          ? c.cronograma.map((p) => {
              const pHist = h.parcelas && h.parcelas[String(p.numero)];
              return pHist ? { ...p, pago: pHist.pago === true, status: pHist.status || p.status } : p;
            })
          : Object.values(h.parcelas || {}).sort((a, b) => Number(a.numero) - Number(b.numero));

        const fotoPerfilDataUrl = await carregarFotoPerfilDataUrl();
        const pdfInfo = gerarPdfContrato(cad, {
          ...h,
          ...c,
          valorOriginal: c.valorOriginal ?? h.valorOriginal,
          juros: c.juros ?? h.juros,
          jurosPercentual: c.jurosPercentual ?? h.jurosPercentual,
          total: c.total ?? h.total,
          numParcelas: c.numParcelas ?? h.numParcelas,
          valorParcela: c.valorParcela ?? h.valorParcela,
          chavePix: c.chavePix || h.chavePix || PIX_EMPRESA.chaveExibicao,
          cronograma,
          texto: c.texto || "Contrato registrado eletronicamente."
        }, fotoPerfilDataUrl);

        if (pdfInfo && baixarBlobNoNavegador(pdfInfo.blob, pdfInfo.nomeArquivo)) {
          mostrarToast("2ª via do contrato baixada em PDF!", "sucesso");
        } else {
          mostrarToast("Não foi possível gerar o PDF.", "erro");
        }
      } catch (e) {
        mostrarToast("Erro ao gerar a 2ª via em PDF: " + (e?.message || "tente novamente."), "erro");
      }
    };

    window.pagarParcelaPix = (parcelaKey) => {
      if (!contratoHistoricoDados) return;
      const cad = contratoHistoricoDados.cadastro || {};
      const h = contratoHistoricoDados.historico || {};
      const p = (h.parcelas || {})[parcelaKey];
      if (!p) return;

      const horaP = normalizarHora(p.horaVencimento || h.horaVencimento || "23:59");
      const vencTxt = p.textoExtenso || `dia ${formatarDataBR(p.vencimento)} às ${horaP}`;
      const numParcTotal = Number(h.numParcelas || Object.keys(h.parcelas || {}).length || 1);

      abrirTelaPix({
        titulo: `Pix — Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(numParcTotal)}`,
        subtitulo: "Escaneie o QR Code ou copie o código ou chave abaixo para pagar esta parcela.",
        valor: Number(p.valor || 0),
        descricao: `Parcela ${padZeroNumero(p.numero)} de ${padZeroNumero(numParcTotal)} — ${cad.nome || "Cliente"}`,
        vencimentoTexto: vencTxt,
        txid: `${cad.idCliente || "MMO"}P${p.numero}${String(contratoHistoricoDados.idContrato || "").slice(-4)}`,
        cliente: { ...cad, pasta: contratoHistoricoDados.pasta },
        contratoId: contratoHistoricoDados.idContrato || "",
        parcelaNumero: Number(p.numero),
        numParcelas: numParcTotal,
        mostrarAcoesContrato: false,
        retorno: "TELA_CONTRATO_PARCELAS"
      });
    };

    window.enviarComprovanteDaParcela = async (parcelaKey) => {
      if (!contratoHistoricoDados) return;
      const cad = contratoHistoricoDados.cadastro || {};
      const cli = { ...cad, pasta: contratoHistoricoDados.pasta };
      origemComprovante = "CONTRATO";
      compCliente = null;
      resetarFormularioComprovante();
      mostrarTela("telaComprovante");
      await abrirFormularioComprovanteParaCliente(cli, {
        contratoId: contratoHistoricoDados.idContrato || "",
        parcelaNumero: Number(parcelaKey || 0)
      });
    };

    // ================= TELA 06: ENVIAR COMPROVANTE =================
    function mostrarPassoComprovante(passo) {
      passoCompAtual = passo;
      document.getElementById("compPassoEmail").classList.toggle("hidden", passo !== 1);
      document.getElementById("compPassoEnvio").classList.toggle("hidden", passo !== 2);
      rolarParaTopo();
    }

    window.resetarArquivoComprovante = () => {
      compEhPdfOriginal = false;
      compImagemDataUrl = null;
      compImagemLargura = 0;
      compImagemAltura = 0;
      compPdfBlob = null;
      compPdfFile = null;
      compPdfNome = "";
      compPdfDirty = false;

      const inp = document.getElementById("compInputArquivo");
      if (inp) inp.value = "";
      document.getElementById("compPdfStatus").classList.add("hidden");
      alternarVisibilidadeFlex(document.getElementById("compPreviewWrap"), false);
      const img = document.getElementById("compPreviewImg");
      if (img) img.src = "";
      alternarVisibilidadeFlex(document.getElementById("compAreaUpload"), true);
      document.getElementById("compErroEnvio").textContent = "";
      document.getElementById("compSucessoEnvio").classList.add("hidden");
    };

    function resetarFormularioComprovante() {
      compParcelasOpcoes = [];
      document.getElementById("compValorPago").value = "";
      document.getElementById("compSelectContratoWrap").classList.add("hidden");
      document.getElementById("compSelectContrato").innerHTML = "";
      document.getElementById("compInfoParcelaSel").textContent = "";
      const btn = document.getElementById("btnCompEnviarPdf");
      btn.disabled = false;
      btn.innerHTML = `<span>Enviar Comprovante</span>`;
      window.resetarArquivoComprovante();
    }

    window.iniciarEnvioComprovante = async (origem = "MENU") => {
      origemComprovante = origem;
      compCliente = null;
      document.getElementById("compEmailBusca").value = "";
      document.getElementById("compErroEmail").textContent = "";
      resetarFormularioComprovante();

      const btnVer = document.getElementById("btnCompVerificarEmail");
      btnVer.disabled = false;
      btnVer.textContent = "Verificar e continuar →";

      atualizarAtalhoUltimoCliente("compAtalhoUltimoCliente", "compUltimoNome", "compUltimoEmail");

      if (origem === "PIX" && contextoPixAtual && contextoPixAtual.cliente && contextoPixAtual.cliente.email) {
        mostrarTela("telaComprovante");
        await abrirFormularioComprovanteParaCliente(contextoPixAtual.cliente, {
          contratoId: contextoPixAtual.contratoId || "",
          parcelaNumero: contextoPixAtual.parcelaNumero || 0,
          valorSugerido: contextoPixAtual.valor || 0
        });
        return;
      }

      if (origem === "MENU" && clienteAtual && clienteAtual.email) {
        document.getElementById("compEmailBusca").value = clienteAtual.email;
      }

      mostrarTela("telaComprovante");
      mostrarPassoComprovante(1);
    };

    window.irCadastroComprovante = () => {
      const emailDigitado = document.getElementById("compEmailBusca").value.trim().toLowerCase();
      abrirCadastro("COMPROVANTE", validarEmail(emailDigitado) ? emailDigitado : "", null);
    };

    window.verificarEmailComprovante = async () => {
      const email = document.getElementById("compEmailBusca").value.trim().toLowerCase();
      const erro = document.getElementById("compErroEmail");
      const btn = document.getElementById("btnCompVerificarEmail");

      if (!validarEmail(email)) {
        erro.textContent = "Digite um e-mail válido.";
        return;
      }

      erro.textContent = "";
      btn.disabled = true;
      btn.textContent = "Verificando na nuvem...";

      try {
        const encontrado = await buscarClienteNoBanco(email);
        if (!encontrado) {
          erro.textContent = "E-mail não encontrado na nuvem. Confira a digitação ou faça seu cadastro agora.";
          return;
        }
        if (!clienteCadastroCompleto(encontrado)) {
          mostrarToast("Complete os dados obrigatórios do seu cadastro primeiro.", "aviso");
          abrirCadastro("COMPROVANTE", email, encontrado);
          return;
        }
        salvarUltimoClienteLocal(encontrado);
        await abrirFormularioComprovanteParaCliente(encontrado);
      } catch (e) {
        erro.textContent = "Erro ao consultar cadastro: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "Verificar e continuar →";
      }
    };

    async function abrirFormularioComprovanteParaCliente(cliente, preSelecao = null) {
      compCliente = cliente;
      resetarFormularioComprovante();
      salvarUltimoClienteLocal(cliente);

      document.getElementById("compDadosCliente").innerHTML = `
        <div class="rounded-xl border border-sky-500/40 bg-sky-950/25 p-3.5 text-xs sm:text-sm space-y-1 leading-relaxed">
          ${cliente.idCliente ? `<span class="inline-block mb-0.5 px-2 py-0.5 rounded bg-emerald-600/25 border border-emerald-500/40 text-emerald-300 font-mono text-[11px] font-bold">ID: ${escHtml(cliente.idCliente)}</span>` : ""}
          <div><strong class="text-sky-300">Cliente identificado:</strong> ${escHtml(cliente.nome)}</div>
          <div class="text-slate-300">Cadastro de Pessoas Físicas (CPF): ${escHtml(mascararCPF(cliente.cpf))} • Tel.: ${escHtml(cliente.telefone)}</div>
          <div class="text-slate-300">E-mail: ${escHtml(cliente.email)}</div>
          <div class="text-slate-400 text-xs">${formatarEnderecoHtml(cliente.endereco, cliente.enderecoDetalhes)}</div>
        </div>
      `;

      try {
        const contratos = await buscarContratosNaNuvemPorEmail(cliente.email);
        compParcelasOpcoes = [];

        contratos.forEach(item => {
          const h = item.historico || {};
          const c = item.contrato || {};
          const parcelasObj = h.parcelas || {};
          const chaves = Object.keys(parcelasObj).sort((a, b) => Number(a) - Number(b));
          const tipoLabel = h.formaPagamento === "PIX_AVISTA" ? "À Vista" : "Parcelado";
          const totalP = Number(h.numParcelas || chaves.length || 1);

          chaves.forEach(k => {
            const p = parcelasObj[k];
            const pago = p.pago === true || p.status === "PAGA";
            if (!pago) {
              const horaP = normalizarHora(p.horaVencimento || h.horaVencimento || "23:59");
              compParcelasOpcoes.push({
                idContrato: item.idContrato,
                tipo: tipoLabel,
                descricao: c.descricaoServico || h.descricaoServico || h.descricao || tipoLabel,
                parcelaNumero: Number(p.numero),
                numParcelas: totalP,
                valor: Number(p.valor || 0),
                vencimento: p.vencimento || "",
                horaVencimento: horaP,
                textoExtenso: p.textoExtenso || `dia ${formatarDataBR(p.vencimento)} às ${horaP}`
              });
            }
          });
        });

        const wrapSel = document.getElementById("compSelectContratoWrap");
        const sel = document.getElementById("compSelectContrato");
        if (compParcelasOpcoes.length > 0) {
          sel.innerHTML = `<option value="">Outro pagamento / Pagamento avulso</option>`;
          compParcelasOpcoes.forEach((op, idx) => {
            const label = `${op.tipo} — Parcela ${padZeroNumero(op.parcelaNumero)} de ${padZeroNumero(op.numParcelas)} — ${formatarRealSemNbsp(op.valor)} (vence ${formatarDataBR(op.vencimento)})`;
            sel.innerHTML += `<option value="${idx}">${escHtml(label)}</option>`;
          });
          wrapSel.classList.remove("hidden");

          if (preSelecao && (preSelecao.contratoId || preSelecao.parcelaNumero)) {
            const idxEncontrado = compParcelasOpcoes.findIndex(op =>
              (!preSelecao.contratoId || op.idContrato === preSelecao.contratoId) &&
              (!preSelecao.parcelaNumero || op.parcelaNumero === Number(preSelecao.parcelaNumero))
            );
            if (idxEncontrado >= 0) {
              sel.value = String(idxEncontrado);
              window.aoTrocarParcelaComprovante();
            }
          }
        }

        if (preSelecao && preSelecao.valorSugerido > 0 && !document.getElementById("compValorPago").value) {
          definirValorMoeda(document.getElementById("compValorPago"), preSelecao.valorSugerido);
        }
      } catch (e) {}

      mostrarPassoComprovante(2);
    }

    window.aoTrocarParcelaComprovante = () => {
      const sel = document.getElementById("compSelectContrato");
      const info = document.getElementById("compInfoParcelaSel");
      const idx = sel.value;

      if (idx === "" || !compParcelasOpcoes[Number(idx)]) {
        info.textContent = "";
        window.aoAlterarDadosComprovante();
        return;
      }

      const op = compParcelasOpcoes[Number(idx)];
      definirValorMoeda(document.getElementById("compValorPago"), op.valor);
      info.innerHTML = `Vencimento limite: ${naoQuebrarDataHoraHtml(op.textoExtenso)}`;
      window.aoAlterarDadosComprovante();
    };

    window.aoAlterarDadosComprovante = () => {
      document.getElementById("compErroEnvio").textContent = "";
      document.getElementById("compSucessoEnvio").classList.add("hidden");
      if (compImagemDataUrl && !compEhPdfOriginal) {
        compPdfDirty = true;
      }
    };

    function obterParcelaSelecionadaComprovante() {
      const idx = document.getElementById("compSelectContrato").value;
      if (idx === "" || !compParcelasOpcoes[Number(idx)]) return null;
      return compParcelasOpcoes[Number(idx)];
    }

    function lerArquivoComoDataUrl(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(String(reader.result || ""));
        reader.onerror = () => reject(new Error("Não foi possível ler o arquivo escolhido."));
        reader.readAsDataURL(file);
      });
    }

    function carregarImagemParaCanvas(dataUrl) {
      return new Promise((resolve, reject) => {
        const img = new Image();
        img.onload = () => resolve(img);
        img.onerror = () => reject(new Error("Formato de imagem inválido."));
        img.src = dataUrl;
      });
    }

    async function gerarPdfDoComprovante() {
      const jsPDFRef = window.jspdf?.jsPDF;
      if (!jsPDFRef) {
        throw new Error("A biblioteca de conversão para PDF não carregou. Recarregue a página e tente novamente.");
      }
      if (!compCliente) {
        throw new Error("Identifique seu cadastro antes de anexar o comprovante.");
      }

      const doc = new jsPDFRef({
        orientation: "p",
        unit: "mm",
        format: "a4",
        compress: true
      });

      const parcelaSel = obterParcelaSelecionadaComprovante();
      const valorPago = obterValorMoeda(document.getElementById("compValorPago"));
      const enviadoEm = formatarDataHoraPorExtenso(new Date().toISOString());

      doc.setFillColor(15, 23, 42);
      doc.rect(0, 0, 210, 24, "F");
      doc.setTextColor(255, 255, 255);
      doc.setFont("helvetica", "bold");
      doc.setFontSize(13);
      doc.text("marcondes mão na obra — Comprovante de Pagamento", 12, 11);
      doc.setFont("helvetica", "normal");
      doc.setFontSize(8.5);
      doc.text(sanitizarTextoPdf(`Enviado eletronicamente no ${enviadoEm}`), 12, 18);

      const linhasInfo = [
        ...(compCliente.idCliente ? [`ID do cliente: ${compCliente.idCliente}`] : []),
        `Cliente: ${compCliente.nome || "-"}`,
        `Cadastro de Pessoas Físicas (CPF): ${compCliente.cpf || "-"} | Telefone: ${compCliente.telefone || "-"}`,
        `E-mail: ${compCliente.email || "-"}`,
        `Valor pago informado: ${valorPago > 0 ? formatarRealSemNbsp(valorPago) : "Não informado"}`
      ];
      if (parcelaSel) {
        linhasInfo.push(`Referência: ${parcelaSel.tipo} — Parcela ${padZeroNumero(parcelaSel.parcelaNumero)} de ${padZeroNumero(parcelaSel.numParcelas)} (vence ${parcelaSel.textoExtenso})`);
      }

      let y = 32;
      doc.setTextColor(15, 23, 42);
      doc.setFontSize(9.5);
      doc.setFont("helvetica", "normal");

      linhasInfo.forEach(linha => {
        const quebradas = doc.splitTextToSize(sanitizarTextoPdf(linha), 186);
        doc.text(quebradas, 12, y);
        y += quebradas.length * 4.8;
      });

      y += 2;
      doc.setDrawColor(203, 213, 225);
      doc.line(12, y, 198, y);
      y += 6;

      const larguraMax = 186;
      const alturaMax = Math.max(40, 285 - y);
      const ratio = compImagemLargura / Math.max(1, compImagemAltura);
      let drawW = larguraMax;
      let drawH = drawW / ratio;
      if (drawH > alturaMax) {
        drawH = alturaMax;
        drawW = drawH * ratio;
      }
      const xPos = (210 - drawW) / 2;

      doc.addImage(compImagemDataUrl, "JPEG", xPos, y, drawW, drawH, undefined, "FAST");

      const nomeBase = slugArquivo(compCliente.nome);
      const refParc = parcelaSel ? `_p${padZeroNumero(parcelaSel.parcelaNumero)}` : "";
      const nomePdf = `comprovante_${nomeBase}${refParc}_${Date.now()}.pdf`;
      const blob = doc.output("blob");

      compPdfBlob = blob;
      compPdfFile = criarArquivoPdfSeguro(blob, nomePdf);
      compPdfNome = nomePdf;
      compPdfDirty = false;
    }

    window.processarArquivoComprovante = async (input) => {
      const file = input?.files?.[0];
      if (!file) return;

      const erro = document.getElementById("compErroEnvio");
      const status = document.getElementById("compPdfStatus");
      const badge = document.getElementById("compPdfBadge");
      const nomeEl = document.getElementById("compNomePdf");
      const tamEl = document.getElementById("compResumoTamanhos");
      const previewWrap = document.getElementById("compPreviewWrap");
      const previewImg = document.getElementById("compPreviewImg");

      erro.textContent = "";
      document.getElementById("compSucessoEnvio").classList.add("hidden");

      if (!file.size) {
        erro.textContent = "O arquivo selecionado está vazio. Escolha outra foto ou PDF.";
        input.value = "";
        return;
      }

      try {
        const ehPdf = file.type === "application/pdf" || /\.pdf$/i.test(file.name);
        const ehImg = file.type.startsWith("image/") || /\.(jpe?g|png|webp|bmp|gif)$/i.test(file.name);

        if (!ehPdf && !ehImg) {
          erro.textContent = "Escolha uma imagem (JPG, PNG, WEBP) ou um arquivo PDF.";
          return;
        }

        const nomeBase = slugArquivo(compCliente?.nome || "cliente");
        const parcelaSel = obterParcelaSelecionadaComprovante();
        const refParc = parcelaSel ? `_p${padZeroNumero(parcelaSel.parcelaNumero)}` : "";

        if (ehPdf) {
          if (file.size > LIMITE_MAX_PDF_RAW_BYTES) {
            erro.textContent = "Este PDF é muito grande para envio. Escolha um arquivo menor ou tire uma foto do comprovante.";
            input.value = "";
            return;
          }

          compEhPdfOriginal = true;
          compImagemDataUrl = null;
          compPdfNome = `comprovante_${nomeBase}${refParc}_${Date.now()}.pdf`;
          compPdfBlob = file;
          compPdfFile = criarArquivoPdfSeguro(file, compPdfNome);
          compPdfDirty = false;

          badge.textContent = "✅ Arquivo PDF pronto para envio";
          nomeEl.textContent = compPdfNome;
          tamEl.textContent = `Tamanho: ${formatarTamanhoArquivo(file.size)}`;
          alternarVisibilidadeFlex(previewWrap, false);
          status.classList.remove("hidden");
          alternarVisibilidadeFlex(document.getElementById("compAreaUpload"), false);
          return;
        }

        const dataUrl = await lerArquivoComoDataUrl(file);
        const img = await carregarImagemParaCanvas(dataUrl);

        const maxDim = 2200;
        let w = img.naturalWidth || img.width;
        let h = img.naturalHeight || img.height;
        if (w > maxDim || h > maxDim) {
          const escala = Math.min(maxDim / w, maxDim / h);
          w = Math.round(w * escala);
          h = Math.round(h * escala);
        }

        const canvas = document.createElement("canvas");
        canvas.width = w;
        canvas.height = h;
        const ctx = canvas.getContext("2d");
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, w, h);
        ctx.drawImage(img, 0, 0, w, h);

        compEhPdfOriginal = false;
        compImagemDataUrl = canvas.toDataURL("image/jpeg", 0.90);
        compImagemLargura = w;
        compImagemAltura = h;

        await gerarPdfDoComprovante();

        badge.textContent = "✅ Imagem convertida para PDF com sucesso!";
        nomeEl.textContent = compPdfNome;
        tamEl.textContent = `Imagem original: ${formatarTamanhoArquivo(file.size)} • PDF gerado: ${formatarTamanhoArquivo(compPdfBlob.size)}`;
        previewImg.src = compImagemDataUrl;
        alternarVisibilidadeFlex(previewWrap, true);
        status.classList.remove("hidden");
        alternarVisibilidadeFlex(document.getElementById("compAreaUpload"), false);
      } catch (e) {
        erro.textContent = e?.message || "Erro ao processar o arquivo escolhido.";
      }
    };

    window.enviarComprovantePdf = async () => {
      if (enviandoComprovante) return;

      const erro = document.getElementById("compErroEnvio");
      const sucessoBox = document.getElementById("compSucessoEnvio");
      const sucessoTitulo = document.getElementById("compSucessoTitulo");
      const sucessoTxt = document.getElementById("compSucessoTexto");
      const btn = document.getElementById("btnCompEnviarPdf");

      const valorPago = obterValorMoeda(document.getElementById("compValorPago"));
      const parcelaSel = obterParcelaSelecionadaComprovante();

      erro.textContent = "";
      sucessoBox.classList.add("hidden");

      if (!compCliente) {
        erro.textContent = "Identifique seu cadastro antes de enviar o comprovante.";
        return;
      }
      if (!valorPago || valorPago <= 0) {
        erro.textContent = "Informe o valor pago maior que R$ 0,00.";
        document.getElementById("compValorPago").focus();
        return;
      }
      if (!compPdfBlob && !compImagemDataUrl) {
        erro.textContent = "Anexe a foto ou o arquivo PDF do comprovante antes de enviar.";
        return;
      }

      enviandoComprovante = true;
      btn.disabled = true;
      btn.innerHTML = `<span>Enviando comprovante...</span>`;

      try {
        if (!compEhPdfOriginal && compImagemDataUrl && (compPdfDirty || !compPdfBlob)) {
          await gerarPdfDoComprovante();
        }

        const dataUrlPdf = await blobParaDataUrl(compPdfBlob);
        const base64Limpo = dataUrlPdf.includes(",") ? dataUrlPdf.split(",")[1] : dataUrlPdf;
        if (!base64Limpo || base64Limpo.length > LIMITE_MAX_BASE64_CHARS) {
          throw new Error("O arquivo excedeu o limite máximo permitido para envio.");
        }

        const payload = {
          acao: "enviar_comprovante",
          enviadoEmISO: new Date().toISOString(),
          cliente: {
            idCliente: compCliente.idCliente || "",
            nome: compCliente.nome || "",
            cpf: compCliente.cpf || "",
            telefone: compCliente.telefone || "",
            email: compCliente.email || "",
            endereco: formatarEnderecoSemQuebra(compCliente.endereco, compCliente.enderecoDetalhes),
            pasta: compCliente.pasta || ""
          },
          pagamento: {
            valorPago: Number(valorPago.toFixed(2)),
            valorPagoFormatado: formatarRealSemNbsp(valorPago),
            observacao: "",
            idContrato: parcelaSel?.idContrato || "",
            tipo: parcelaSel?.tipo || "AVULSO",
            parcelaNumero: parcelaSel?.parcelaNumero || 0,
            numParcelas: parcelaSel?.numParcelas || 0,
            vencimento: parcelaSel?.vencimento || "",
            horaVencimento: parcelaSel?.horaVencimento || ""
          },
          arquivo: {
            nome: compPdfNome || `comprovante_${Date.now()}.pdf`,
            mimeType: "application/pdf",
            tamanhoBytes: compPdfBlob.size,
            base64: base64Limpo
          }
        };

        const resp = await fetchComTimeout(URL_PLANILHA_COMPROVANTE, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        }, 65000);

        let respJson = null;
        const respTxt = await resp.text();
        try {
          respJson = JSON.parse(respTxt);
        } catch (e) {}

        // Garante erro real caso o Google devolva página HTML de login/permissão em vez de JSON
        if (!resp.ok || !respJson || respJson.ok === false) {
          throw new Error(respJson?.erro || "Não foi possível confirmar o envio na planilha. Verifique se o script está implantado para 'Qualquer pessoa'.");
        }

        const statusEmp = respJson.statusEmailEmpresa;
        const statusCli = respJson.statusEmailCliente;
        const falhas = [];
        if (typeof statusEmp === "string" && statusEmp !== "Enviado") {
          falhas.push(`Empresa: ${statusEmp || "não informado"}`);
        }
        if (typeof statusCli === "string" && statusCli !== "Enviado") {
          falhas.push(`Cliente: ${statusCli || "não informado"}`);
        }
        if (!falhas.length && respJson.emailEnviado === false) {
          falhas.push(respJson.erroEmail || "falha no envio de e-mail");
        }

        if (falhas.length > 0) {
          sucessoBox.className = "rounded-xl border border-amber-500/50 bg-amber-950/25 p-4 text-sm text-amber-200 leading-relaxed space-y-3";
          sucessoTitulo.className = "block text-amber-300";
          sucessoTitulo.textContent = "⚠️ Comprovante salvo, mas houve aviso no e-mail";
          sucessoTxt.innerHTML = `Seu comprovante <strong>${escHtml(compPdfNome)}</strong> no valor de <strong>${escHtml(formatarReal(valorPago))}</strong> foi registrado na planilha e no Drive, porém ocorreu um aviso no e-mail (${escHtml(falhas.join(" | "))}).`;
          sucessoBox.classList.remove("hidden");
          mostrarToast("Comprovante salvo! Verifique o aviso de e-mail.", "aviso");
        } else {
          sucessoBox.className = "rounded-xl border border-emerald-500/50 bg-emerald-950/30 p-4 text-sm text-emerald-200 leading-relaxed space-y-3";
          sucessoTitulo.className = "block text-emerald-300";
          sucessoTitulo.textContent = "✅ Comprovante enviado com sucesso!";
          sucessoTxt.innerHTML = `Seu comprovante <strong>${escHtml(compPdfNome)}</strong> no valor de <strong>${escHtml(formatarReal(valorPago))}</strong> foi recebido e encaminhado para conferência.`;
          sucessoBox.classList.remove("hidden");
          mostrarToast("Comprovante enviado com sucesso!", "sucesso");
        }
      } catch (e) {
        erro.textContent = e?.message || "Erro ao enviar comprovante. Verifique sua internet e tente novamente.";
      } finally {
        enviandoComprovante = false;
        btn.disabled = false;
        btn.innerHTML = `<span>Enviar Comprovante</span>`;
      }
    };

    // ================= ACESSO OCULTO E PAINEL DO ADMINISTRADOR =================
    function lerBloqueioAdmin() {
      try {
        const raw = localStorage.getItem(ADMIN_LOCK_KEY);
        if (!raw) return { tentativas: 0, bloqueadoAte: 0 };
        const parsed = JSON.parse(raw);
        return {
          tentativas: Number(parsed?.tentativas || 0),
          bloqueadoAte: Number(parsed?.bloqueadoAte || 0)
        };
      } catch (e) {
        return { tentativas: 0, bloqueadoAte: 0 };
      }
    }

    function salvarBloqueioAdmin(estado) {
      try {
        localStorage.setItem(ADMIN_LOCK_KEY, JSON.stringify({
          tentativas: Number(estado?.tentativas || 0),
          bloqueadoAte: Number(estado?.bloqueadoAte || 0)
        }));
      } catch (e) {}
    }

    function gerarSaltAleatorio() {
      try {
        if (window.crypto && typeof window.crypto.getRandomValues === "function") {
          const arr = new Uint8Array(16);
          window.crypto.getRandomValues(arr);
          return Array.from(arr).map(b => b.toString(16).padStart(2, "0")).join("");
        }
      } catch (e) {}
      return `${Date.now().toString(16)}${Math.random().toString(16).slice(2, 18)}`;
    }

    async function gerarHashSenhaAdmin(senha, salt) {
      return await sha256(`${String(salt || "")}:${String(senha || "")}`);
    }

    function comparacaoSeguraTexto(a, b) {
      const sA = String(a || "");
      const sB = String(b || "");
      if (sA.length !== sB.length) return false;
      let diff = 0;
      for (let i = 0; i < sA.length; i++) {
        diff |= sA.charCodeAt(i) ^ sB.charCodeAt(i);
      }
      return diff === 0;
    }

    window.aoTocarFotoPerfilAdmin = async () => {
      contadorToquesFotoAdmin += 1;
      clearTimeout(timerResetToquesAdmin);
      timerResetToquesAdmin = setTimeout(() => {
        contadorToquesFotoAdmin = 0;
      }, 2200);

      if (contadorToquesFotoAdmin < 5) return;
      contadorToquesFotoAdmin = 0;
      clearTimeout(timerResetToquesAdmin);

      if (adminSessaoLiberada) {
        abrirPainelAdmin();
        return;
      }

      await abrirModalAdminAuth();
    };

    async function abrirModalAdminAuth() {
      const modal = document.getElementById("modalAdminAuth");
      const titulo = document.getElementById("adminAuthTitulo");
      const sub = document.getElementById("adminAuthSubtitulo");
      const confirmWrap = document.getElementById("adminAuthConfirmWrap");
      const btn = document.getElementById("btnAdminAuthConfirmar");
      const inpSenha = document.getElementById("adminAuthSenha");
      const inpConf = document.getElementById("adminAuthSenhaConfirm");
      const erro = document.getElementById("adminAuthErro");

      if (!modal) return;
      inpSenha.value = "";
      inpConf.value = "";
      inpSenha.type = "password";
      erro.textContent = "";
      btn.disabled = true;
      btn.textContent = "Verificando...";

      alternarVisibilidadeFlex(modal, true);

      let falhaLeituraAuth = false;
      try {
        const snap = await get(ref(db, `${CONFIG_SISTEMA}/adminAuth`));
        if (snap.exists() && snap.val()?.hash && snap.val()?.salt) {
          adminAuthCache = snap.val();
        } else {
          adminAuthCache = null;
        }
      } catch (e) {
        falhaLeituraAuth = true;
        erro.textContent = "Sem conexão com a nuvem para verificar a senha. Verifique sua internet e tente novamente.";
      }

      // Evita oferecer criação de nova senha caso a leitura da nuvem tenha falhado offline
      if (falhaLeituraAuth && !adminAuthCache) {
        adminModoPrimeiroAcesso = false;
        titulo.textContent = "Acesso do administrador";
        sub.textContent = "Não foi possível consultar a nuvem agora. Feche e tente novamente com internet.";
        confirmWrap.classList.add("hidden");
        btn.textContent = "Tentar entrar";
        btn.disabled = false;
        return;
      }

      adminModoPrimeiroAcesso = !adminAuthCache;

      if (adminModoPrimeiroAcesso) {
        titulo.textContent = "Criar senha do administrador";
        sub.textContent = "Primeiro acesso detectado. Defina uma senha (mínimo 06 caracteres) para proteger o painel.";
        confirmWrap.classList.remove("hidden");
        btn.textContent = "Criar e entrar";
      } else {
        titulo.textContent = "Acesso do administrador";
        sub.textContent = "Digite a senha salva na nuvem para abrir o painel de perfil, cores e configurações.";
        confirmWrap.classList.add("hidden");
        btn.textContent = "Entrar";
      }

      btn.disabled = false;
      setTimeout(() => inpSenha.focus(), 80);
    }

    window.fecharModalAdminAuth = () => {
      alternarVisibilidadeFlex(document.getElementById("modalAdminAuth"), false);
    };

    window.alternarVisibilidadeSenhaAdmin = (inputId, btn) => {
      const inp = document.getElementById(inputId);
      if (!inp) return;
      const mostrar = inp.type === "password";
      inp.type = mostrar ? "text" : "password";
      if (btn) btn.textContent = mostrar ? "🙈" : "👁️";
    };

    window.confirmarSenhaAdmin = async () => {
      const inpSenha = document.getElementById("adminAuthSenha");
      const inpConf = document.getElementById("adminAuthSenhaConfirm");
      const erro = document.getElementById("adminAuthErro");
      const btn = document.getElementById("btnAdminAuthConfirmar");

      const senha = inpSenha.value;
      const conf = inpConf.value;
      erro.textContent = "";

      const bloqueio = lerBloqueioAdmin();
      if (bloqueio.bloqueadoAte > Date.now()) {
        const seg = Math.ceil((bloqueio.bloqueadoAte - Date.now()) / 1000);
        erro.textContent = `Muitas tentativas incorretas. Aguarde ${seg} segundos para tentar novamente.`;
        return;
      }

      if (!senha) {
        erro.textContent = "Digite a senha.";
        inpSenha.focus();
        return;
      }

      btn.disabled = true;
      btn.textContent = "Validando...";

      try {
        if (adminModoPrimeiroAcesso) {
          if (senha.length < 6) {
            erro.textContent = "A senha deve ter pelo menos 06 caracteres.";
            inpSenha.focus();
            return;
          }
          if (senha !== conf) {
            erro.textContent = "A confirmação da senha não confere.";
            inpConf.focus();
            return;
          }
          const salt = gerarSaltAleatorio();
          const hash = await gerarHashSenhaAdmin(senha, salt);
          const novoAuth = {
            algoritmo: "SHA-256",
            salt,
            hash,
            atualizadoEm: new Date().toISOString()
          };
          await set(ref(db, `${CONFIG_SISTEMA}/adminAuth`), novoAuth);
          adminAuthCache = novoAuth;
          adminSessaoLiberada = true;
          salvarBloqueioAdmin({ tentativas: 0, bloqueadoAte: 0 });
          window.fecharModalAdminAuth();
          mostrarToast("Senha criada e painel liberado!", "sucesso");
          abrirPainelAdmin();
          return;
        }

        if (!adminAuthCache) {
          const snap = await get(ref(db, `${CONFIG_SISTEMA}/adminAuth`));
          adminAuthCache = snap.exists() ? snap.val() : null;
        }
        if (!adminAuthCache || !adminAuthCache.hash || !adminAuthCache.salt) {
          adminModoPrimeiroAcesso = true;
          document.getElementById("adminAuthConfirmWrap").classList.remove("hidden");
          erro.textContent = "Nenhuma senha cadastrada ainda. Confirme a senha acima para criar.";
          return;
        }

        const hashDigitado = await gerarHashSenhaAdmin(senha, adminAuthCache.salt);
        if (!comparacaoSeguraTexto(hashDigitado, adminAuthCache.hash)) {
          const novasTent = (bloqueio.tentativas || 0) + 1;
          if (novasTent >= 5) {
            salvarBloqueioAdmin({ tentativas: 0, bloqueadoAte: Date.now() + 60000 });
            erro.textContent = "05 tentativas incorretas. Acesso bloqueado por 60 segundos.";
          } else {
            salvarBloqueioAdmin({ tentativas: novasTent, bloqueadoAte: 0 });
            erro.textContent = `Senha incorreta. Tentativa ${padZeroNumero(novasTent)} de 05.`;
          }
          inpSenha.select();
          return;
        }

        salvarBloqueioAdmin({ tentativas: 0, bloqueadoAte: 0 });
        adminSessaoLiberada = true;
        window.fecharModalAdminAuth();
        abrirPainelAdmin();
      } catch (e) {
        erro.textContent = "Erro ao validar acesso: " + (e?.message || "verifique sua conexão.");
      } finally {
        btn.disabled = false;
        btn.textContent = adminModoPrimeiroAcesso ? "Criar e entrar" : "Entrar";
      }
    };

    function sincronizarFotoPerfilAdmin() {
      const imgHeader = document.getElementById("imgPerfilHeader");
      const imgAdmin = document.getElementById("imgPerfilAdmin");
      const fallbackAdmin = document.getElementById("fallbackPerfilAdmin");
      if (!imgAdmin || !fallbackAdmin) return;
      if (imgHeader && !imgHeader.classList.contains("hidden") && imgHeader.src) {
        imgAdmin.src = imgHeader.src;
        imgAdmin.classList.remove("hidden");
        fallbackAdmin.classList.add("hidden");
      } else {
        imgAdmin.classList.add("hidden");
        fallbackAdmin.classList.remove("hidden");
      }
    }

    function atualizarPreviaWhatsappPerfil() {
      const chk = document.getElementById("cfgPerfilWhatsappAtivo");
      const inp = document.getElementById("cfgPerfilWhatsapp");
      const box = document.getElementById("perfilPreviaWhatsappBox");
      const txt = document.getElementById("perfilPreviaWhatsappTexto");
      const link = document.getElementById("perfilPreviaWhatsappLink");
      if (!chk || !inp || !box || !txt || !link) return;

      if (!chk.checked) {
        box.className = "rounded-xl border border-amber-500/40 bg-amber-950/20 p-3 text-xs space-y-1.5";
        txt.className = "block text-amber-300 leading-relaxed font-medium";
        txt.textContent = "O botão do WhatsApp ficará oculto na tela inicial até você ativá-lo novamente.";
        link.classList.add("hidden");
        return;
      }

      const digitos = extrairDigitosWhatsappBrasil(inp.value);
      if (!digitos) {
        box.className = "rounded-xl border border-slate-700 bg-slate-900/50 p-3 text-xs space-y-1.5";
        txt.className = "block text-slate-400 leading-relaxed";
        txt.textContent = "Digite o código de área e o número do WhatsApp (10 ou 11 números).";
        link.classList.add("hidden");
        return;
      }

      if (!validarTelefone(digitos)) {
        box.className = "rounded-xl border border-amber-500/40 bg-amber-950/20 p-3 text-xs space-y-1.5";
        txt.className = "block text-amber-300 leading-relaxed";
        txt.textContent = "Número incompleto ou código de área inválido. Informe 10 ou 11 números (exemplo: 12 99130-1885).";
        link.classList.add("hidden");
        return;
      }

      const fmt = formatarTelefoneExibicao(digitos);
      const url = normalizarLinkWhatsapp(digitos);
      box.className = "rounded-xl border border-emerald-500/40 bg-emerald-950/25 p-3 text-xs space-y-1.5";
      txt.className = "block text-emerald-200 leading-relaxed";
      txt.innerHTML = `Prévia pronta: <strong>${escHtml(fmt)}</strong><span class="block text-[11px] text-slate-300 break-all">${escHtml(url)}</span>`;
      link.href = url;
      link.classList.remove("hidden");
    }

    function preencherAbaPerfilAdmin(c) {
      const cfg = normalizarConfigEmpresa(c);
      const chk = document.getElementById("cfgPerfilWhatsappAtivo");
      const inp = document.getElementById("cfgPerfilWhatsapp");
      const btnLimpar = document.getElementById("btnLimparWhatsappPerfil");
      const badge = document.getElementById("perfilWhatsappBadge");
      const atualTxt = document.getElementById("perfilWhatsappAtualTexto");
      const linkAtual = document.getElementById("perfilLinkTestarAtual");
      const digitos = extrairDigitosWhatsappBrasil(cfg.whatsapp);
      const temNumero = Boolean(digitos);

      sincronizarFotoPerfilAdmin();

      if (chk) chk.checked = temNumero;
      if (inp) {
        inp.value = temNumero ? formatarTelefoneExibicao(digitos) : "";
        inp.disabled = !temNumero;
      }
      if (btnLimpar) btnLimpar.disabled = !temNumero;

      if (badge) {
        badge.textContent = temNumero ? "Ativo" : "Oculto";
        badge.className = temNumero
          ? "inline-block px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-600/25 border border-emerald-500/40 text-emerald-300"
          : "inline-block px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-800 border border-slate-600 text-slate-300";
      }
      if (atualTxt) {
        atualTxt.textContent = temNumero ? formatarTelefoneExibicao(digitos) : "Botão oculto na tela inicial";
      }
      if (linkAtual) {
        if (temNumero) {
          linkAtual.href = normalizarLinkWhatsapp(digitos);
          linkAtual.classList.remove("hidden");
        } else {
          linkAtual.classList.add("hidden");
        }
      }

      atualizarPreviaWhatsappPerfil();
    }

    window.aoAlternarWhatsappAtivoPerfil = () => {
      const chk = document.getElementById("cfgPerfilWhatsappAtivo");
      const inp = document.getElementById("cfgPerfilWhatsapp");
      const btnLimpar = document.getElementById("btnLimparWhatsappPerfil");
      const msg = document.getElementById("adminMsgPerfil");
      if (msg) msg.textContent = "";
      if (inp) inp.disabled = !chk?.checked;
      if (btnLimpar) btnLimpar.disabled = !chk?.checked;
      if (chk?.checked && inp) {
        setTimeout(() => inp.focus(), 60);
      }
      atualizarPreviaWhatsappPerfil();
    };

    window.aoDigitarWhatsappPerfil = (input) => {
      if (!input) return;
      const bruto = String(input.value || "").replace(/\D/g, "");
      if (bruto.startsWith("55") && (bruto.length === 12 || bruto.length === 13)) {
        input.value = bruto.slice(2);
      }
      window.mascaraTelefone(input);
      const msg = document.getElementById("adminMsgPerfil");
      if (msg) msg.textContent = "";
      atualizarPreviaWhatsappPerfil();
    };

    window.limparWhatsappPerfil = () => {
      const inp = document.getElementById("cfgPerfilWhatsapp");
      const msg = document.getElementById("adminMsgPerfil");
      if (inp) {
        inp.value = "";
        inp.focus();
      }
      if (msg) msg.textContent = "";
      atualizarPreviaWhatsappPerfil();
    };

    window.salvarWhatsappPerfilAdmin = async () => {
      const chk = document.getElementById("cfgPerfilWhatsappAtivo");
      const inp = document.getElementById("cfgPerfilWhatsapp");
      const msg = document.getElementById("adminMsgPerfil");
      const btn = document.getElementById("btnSalvarWhatsappPerfil");
      if (!chk || !inp || !msg || !btn) return;

      const exibir = Boolean(chk.checked);
      const digitos = extrairDigitosWhatsappBrasil(inp.value);

      if (exibir && !validarTelefone(digitos)) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Digite um WhatsApp válido com código de área (10 ou 11 números) ou desmarque a opção para ocultar o botão.";
        inp.focus();
        return;
      }

      const valorWhatsapp = exibir ? digitos : "";
      msg.textContent = "";
      btn.disabled = true;
      btn.textContent = "Salvando WhatsApp...";

      try {
        let baseRemota = configEmpresaAtual;
        try {
          const snapEmp = await get(ref(db, `${CONFIG_SISTEMA}/empresa`));
          if (snapEmp.exists() && snapEmp.val() && typeof snapEmp.val() === "object") {
            baseRemota = { ...configEmpresaAtual, ...snapEmp.val() };
          }
        } catch (e) {}

        const novaCfg = normalizarConfigEmpresa({
          ...baseRemota,
          whatsapp: valorWhatsapp
        });

        await set(ref(db, `${CONFIG_SISTEMA}/empresa`), { ...novaCfg, atualizadoEm: new Date().toISOString() });
        configEmpresaAtual = novaCfg;
        try {
          localStorage.setItem(CACHE_CONFIG_KEY, JSON.stringify(novaCfg));
        } catch (e) {}

        atualizarTextosConfigEmpresa();
        preencherInputsEmpresaAdmin(novaCfg);
        preencherAbaPerfilAdmin(novaCfg);

        msg.className = "text-xs font-semibold text-emerald-400";
        msg.textContent = exibir
          ? `✅ WhatsApp atualizado para ${formatarTelefoneExibicao(valorWhatsapp)} na nuvem!`
          : "✅ Botão do WhatsApp ocultado na tela inicial!";
        mostrarToast(exibir ? "Número do WhatsApp salvo na nuvem!" : "WhatsApp ocultado na tela inicial!", "sucesso");
      } catch (e) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Erro ao salvar WhatsApp: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "💾 Salvar WhatsApp na nuvem";
      }
    };

    function atualizarEtiquetasHexCoresAdmin(t) {
      const mapa = [
        ["cfgCorFundoHex", t.corFundo],
        ["cfgCorCabecalhoHex", t.corCabecalho],
        ["cfgCorPrimariaHex", t.corPrimaria],
        ["cfgCorDestaqueHex", t.corDestaque],
        ["cfgCorBordaFotoHex", t.corBordaFoto]
      ];
      mapa.forEach(([id, val]) => {
        const el = document.getElementById(id);
        if (el) el.textContent = String(val || "").toLowerCase();
      });
    }

    function preencherInputsCoresAdmin(tema) {
      const t = normalizarTema(tema);
      const setVal = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.value = val;
      };
      setVal("cfgCorFundo", t.corFundo);
      setVal("cfgCorCabecalho", t.corCabecalho);
      setVal("cfgCorPrimaria", t.corPrimaria);
      setVal("cfgCorDestaque", t.corDestaque);
      setVal("cfgCorBordaFoto", t.corBordaFoto);
      const chkClaro = document.getElementById("cfgTemaClaro");
      if (chkClaro) chkClaro.checked = Boolean(t.claro);
      const chkPdf = document.getElementById("cfgSincronizarPdf");
      if (chkPdf) chkPdf.checked = t.sincronizarPdf !== false;
      atualizarEtiquetasHexCoresAdmin(t);
    }

    function lerTemaDosInputsAdmin() {
      const getVal = (id, fallback) => {
        const el = document.getElementById(id);
        return el ? el.value : fallback;
      };
      const t = normalizarTema({
        corFundo: getVal("cfgCorFundo", TEMAS_PRONTOS.PADRAO.corFundo),
        corCabecalho: getVal("cfgCorCabecalho", TEMAS_PRONTOS.PADRAO.corCabecalho),
        corPrimaria: getVal("cfgCorPrimaria", TEMAS_PRONTOS.PADRAO.corPrimaria),
        corDestaque: getVal("cfgCorDestaque", TEMAS_PRONTOS.PADRAO.corDestaque),
        corBordaFoto: getVal("cfgCorBordaFoto", TEMAS_PRONTOS.PADRAO.corBordaFoto),
        claro: Boolean(document.getElementById("cfgTemaClaro")?.checked),
        sincronizarPdf: document.getElementById("cfgSincronizarPdf")?.checked !== false
      });
      atualizarEtiquetasHexCoresAdmin(t);
      return t;
    }

    function preencherInputsEmpresaAdmin(c) {
      const cfg = normalizarConfigEmpresa(c);
      document.getElementById("cfgJurosPercentual").value = cfg.jurosPercentual;
      document.getElementById("cfgMaxParcelas").value = cfg.maxParcelas;
      document.getElementById("cfgChavePix").value = cfg.chavePixExibicao;
      const empWhats = document.getElementById("empresaWhatsappResumo");
      if (empWhats) {
        const fmtWhats = formatarTelefoneExibicao(cfg.whatsapp);
        empWhats.textContent = fmtWhats || "Oculto na tela inicial";
      }
    }

    function abrirPainelAdmin() {
      document.getElementById("adminMsgPerfil").textContent = "";
      document.getElementById("adminMsgCores").textContent = "";
      document.getElementById("adminMsgEmpresa").textContent = "";
      document.getElementById("adminMsgSenha").textContent = "";
      preencherAbaPerfilAdmin(configEmpresaAtual);
      preencherInputsCoresAdmin(temaSalvoNuvem);
      preencherInputsEmpresaAdmin(configEmpresaAtual);
      window.trocarAbaAdmin("PERFIL");
      alternarVisibilidadeFlex(document.getElementById("modalAdminPainel"), true);
    }

    window.fecharModalAdminPainel = () => {
      aplicarTemaVisual(temaSalvoNuvem, false);
      alternarVisibilidadeFlex(document.getElementById("modalAdminPainel"), false);
    };

    window.trocarAbaAdmin = (aba) => {
      const secoes = {
        PERFIL: ["adminAbaPerfil", "abaBtnPerfil"],
        CORES: ["adminAbaCores", "abaBtnCores"],
        EMPRESA: ["adminAbaEmpresa", "abaBtnEmpresa"],
        PARCELAS: ["adminAbaParcelas", "abaBtnParcelas"],
        SENHA: ["adminAbaSenha", "abaBtnSenha"]
      };
      Object.keys(secoes).forEach(k => {
        const [secId, btnId] = secoes[k];
        const sec = document.getElementById(secId);
        const btn = document.getElementById(btnId);
        const ativo = k === aba;
        if (sec) sec.classList.toggle("hidden", !ativo);
        if (btn) {
          btn.className = ativo
            ? "py-2 px-1 rounded-xl bg-sky-600 text-white cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight"
            : "py-2 px-1 rounded-xl border border-slate-700 text-slate-300 cursor-pointer transition flex flex-col sm:flex-row items-center justify-center gap-0.5 sm:gap-1 leading-tight";
        }
      });
    };

    window.aplicarTemaProntoAdmin = (chave) => {
      const t = TEMAS_PRONTOS[chave];
      if (!t) return;
      preencherInputsCoresAdmin(t);
      aplicarTemaVisual(t, false);
      const msg = document.getElementById("adminMsgCores");
      msg.className = "text-xs font-semibold text-sky-300";
      msg.textContent = `Prévia aplicada: ${t.nome}. Toque em "Salvar cores na nuvem" para fixar para todos.`;
    };

    window.aoMudarCorAdmin = () => {
      const t = lerTemaDosInputsAdmin();
      aplicarTemaVisual(t, false);
      const msg = document.getElementById("adminMsgCores");
      msg.className = "text-xs font-semibold text-amber-300";
      msg.textContent = "Prévia ao vivo ativa — toque em 'Salvar cores na nuvem' para confirmar.";
    };

    window.salvarTemaAdmin = async () => {
      const btn = document.getElementById("btnSalvarTemaAdmin");
      const msg = document.getElementById("adminMsgCores");
      const temaNovo = lerTemaDosInputsAdmin();
      btn.disabled = true;
      btn.textContent = "Salvando na nuvem...";
      try {
        await set(ref(db, `${CONFIG_SISTEMA}/tema`), { ...temaNovo, atualizadoEm: new Date().toISOString() });
        temaSalvoNuvem = temaNovo;
        aplicarTemaVisual(temaNovo, true);
        msg.className = "text-xs font-semibold text-emerald-400";
        msg.textContent = "✅ Cores salvas na nuvem para todos os clientes!";
        mostrarToast("Tema visual salvo na nuvem!", "sucesso");
      } catch (e) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Erro ao salvar cores: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "💾 Salvar cores na nuvem";
      }
    };

    window.restaurarTemaPadraoAdmin = async () => {
      preencherInputsCoresAdmin(TEMAS_PRONTOS.PADRAO);
      aplicarTemaVisual(TEMAS_PRONTOS.PADRAO, false);
      await window.salvarTemaAdmin();
    };

    window.salvarConfigEmpresaAdmin = async () => {
      const btn = document.getElementById("btnSalvarEmpresaAdmin");
      const msg = document.getElementById("adminMsgEmpresa");

      const jurosRaw = Number(document.getElementById("cfgJurosPercentual").value);
      const maxParcRaw = Number(document.getElementById("cfgMaxParcelas").value);
      const chavePixRaw = document.getElementById("cfgChavePix").value.trim();

      if (!Number.isFinite(jurosRaw) || jurosRaw < 0 || jurosRaw > 500) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Informe um percentual de juros válido (entre 0 e 500%).";
        document.getElementById("cfgJurosPercentual").focus();
        return;
      }
      if (!Number.isFinite(maxParcRaw) || !Number.isInteger(maxParcRaw) || maxParcRaw < 2 || maxParcRaw > 12) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "O máximo de parcelas deve ser um número inteiro entre 02 e 12.";
        document.getElementById("cfgMaxParcelas").focus();
        return;
      }
      if (!chavePixRaw) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Informe a chave Pix oficial da empresa.";
        document.getElementById("cfgChavePix").focus();
        return;
      }

      btn.disabled = true;
      btn.textContent = "Salvando configurações...";
      try {
        let baseRemota = configEmpresaAtual;
        try {
          const snapEmp = await get(ref(db, `${CONFIG_SISTEMA}/empresa`));
          if (snapEmp.exists() && snapEmp.val() && typeof snapEmp.val() === "object") {
            baseRemota = { ...configEmpresaAtual, ...snapEmp.val() };
          }
        } catch (e) {}

        const novaCfg = normalizarConfigEmpresa({
          jurosPercentual: jurosRaw,
          maxParcelas: maxParcRaw,
          chavePixExibicao: chavePixRaw,
          whatsapp: baseRemota.whatsapp ?? configEmpresaAtual.whatsapp
        });

        await set(ref(db, `${CONFIG_SISTEMA}/empresa`), { ...novaCfg, atualizadoEm: new Date().toISOString() });
        configEmpresaAtual = novaCfg;
        try {
          localStorage.setItem(CACHE_CONFIG_KEY, JSON.stringify(novaCfg));
        } catch (e) {}
        atualizarTextosConfigEmpresa();
        preencherInputsEmpresaAdmin(novaCfg);
        preencherAbaPerfilAdmin(novaCfg);
        msg.className = "text-xs font-semibold text-emerald-400";
        msg.textContent = "✅ Configurações salvas e atualizadas para todos!";
        mostrarToast("Configurações da empresa salvas!", "sucesso");
      } catch (e) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Erro ao salvar configurações: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "💾 Salvar configurações na nuvem";
      }
    };

    window.buscarClienteAdminParcelas = async () => {
      const termo = document.getElementById("adminBuscaClienteInput").value.trim();
      const box = document.getElementById("adminResultadoParcelas");
      const btn = document.getElementById("btnAdminBuscarCliente");
      adminConfirmacaoParcelaKey = "";

      if (!termo) {
        box.innerHTML = `<p class="text-xs text-amber-300">Digite o e-mail ou o ID único do cliente (ex.: F2356).</p>`;
        return;
      }

      btn.disabled = true;
      btn.textContent = "...";
      box.innerHTML = `<p class="text-xs text-sky-300">Buscando contratos na nuvem...</p>`;

      try {
        let emailAlvo = "";
        if (validarEmail(termo)) {
          emailAlvo = termo.toLowerCase();
        } else {
          const idNorm = normalizarIdCliente(termo);
          if (idNorm) {
            const snapId = await get(ref(db, `${IDS_CLIENTES}/${idNorm}`));
            if (snapId.exists() && snapId.val()?.email) {
              emailAlvo = String(snapId.val().email).trim().toLowerCase();
            }
          }
        }

        if (!emailAlvo) {
          box.innerHTML = `<p class="text-xs text-rose-300">Nenhum cliente encontrado com "${escHtml(termo)}".</p>`;
          return;
        }

        const lista = await buscarContratosNaNuvemPorEmail(emailAlvo);
        if (!lista.length) {
          box.innerHTML = `<p class="text-xs text-amber-300">Cliente (${escHtml(emailAlvo)}) encontrado, mas sem contratos registrados.</p>`;
          return;
        }

        adminClienteEncontrado = { email: emailAlvo, contratos: lista };
        renderizarContratosAdminParcelas();
      } catch (e) {
        box.innerHTML = `<p class="text-xs text-rose-300">Erro ao consultar: ${escHtml(e?.message || "tente novamente.")}</p>`;
      } finally {
        btn.disabled = false;
        btn.textContent = "Buscar";
      }
    };

    function renderizarContratosAdminParcelas() {
      const box = document.getElementById("adminResultadoParcelas");
      if (!adminClienteEncontrado || !adminClienteEncontrado.contratos.length) return;

      const cliCad = adminClienteEncontrado.contratos[0].cadastro || {};
      const blocos = adminClienteEncontrado.contratos.map((item, cIdx) => {
        const h = item.historico || {};
        const c = item.contrato || {};
        const desc = c.descricaoServico || h.descricaoServico || h.descricao || "Contrato";
        const parcelasObj = h.parcelas || {};
        const chaves = Object.keys(parcelasObj).sort((a, b) => Number(a) - Number(b));

        const linhas = chaves.map(k => {
          const p = parcelasObj[k];
          const pago = p.pago === true || p.status === "PAGA";
          const chaveConf = `${cIdx}:${k}`;
          const pedindoConf = adminConfirmacaoParcelaKey === chaveConf;

          return `
            <div class="flex flex-wrap items-center justify-between gap-2 py-2 border-t border-slate-800 text-xs">
              <div class="min-w-0">
                <strong class="text-slate-100">Parcela ${padZeroNumero(p.numero)}</strong> — ${escHtml(p.valorFormatado || formatarRealSemNbsp(p.valor))}
                <span class="block text-[11px] ${pago ? "text-emerald-400" : "text-amber-300"}">
                  ${pago ? "✅ Paga" : `⏳ Pendente • vence ${formatarDataBR(p.vencimento)}`}
                </span>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                ${pedindoConf
                  ? `<button type="button" onclick="confirmarBaixaParcelaAdmin(${cIdx}, '${escHtml(k)}', ${!pago})"
                       class="py-1.5 px-2.5 rounded-lg bg-emerald-600 text-white font-bold text-[11px] cursor-pointer">
                       Confirmar
                     </button>
                     <button type="button" onclick="cancelarBaixaParcelaAdmin()"
                       class="py-1.5 px-2 rounded-lg border border-slate-600 text-slate-300 text-[11px] cursor-pointer">
                       Não
                     </button>`
                  : `<button type="button" onclick="solicitarBaixaParcelaAdmin(${cIdx}, '${escHtml(k)}')"
                       class="py-1.5 px-2.5 rounded-lg border ${pago ? "border-amber-500/50 text-amber-300" : "border-emerald-500/50 text-emerald-300"} font-semibold text-[11px] cursor-pointer">
                       ${pago ? "Reabrir" : "Marcar paga"}
                     </button>`
                }
              </div>
            </div>
          `;
        }).join("");

        return `
          <div class="rounded-xl border border-slate-700 bg-slate-950/40 p-3 space-y-1.5">
            <div class="text-xs">
              <strong class="text-sky-300">${escHtml(desc)}</strong>
              <span class="block text-[11px] text-slate-400">Total: ${escHtml(formatarReal(h.total || c.total || 0))} • ${escHtml(item.idContrato)}</span>
            </div>
            ${linhas}
          </div>
        `;
      }).join("");

      box.innerHTML = `
        <div class="text-xs text-slate-300">
          <strong>${escHtml(cliCad.nome || "Cliente")}</strong> ${cliCad.idCliente ? `(<span class="font-mono text-emerald-300">${escHtml(cliCad.idCliente)}</span>)` : ""} • ${escHtml(adminClienteEncontrado.email)}
        </div>
        ${blocos}
      `;
    }

    window.solicitarBaixaParcelaAdmin = (cIdx, parcelaKey) => {
      adminConfirmacaoParcelaKey = `${cIdx}:${parcelaKey}`;
      renderizarContratosAdminParcelas();
    };

    window.cancelarBaixaParcelaAdmin = () => {
      adminConfirmacaoParcelaKey = "";
      renderizarContratosAdminParcelas();
    };

    window.confirmarBaixaParcelaAdmin = async (cIdx, parcelaKey, marcarComoPaga) => {
      if (!adminClienteEncontrado) return;
      const item = adminClienteEncontrado.contratos[cIdx];
      if (!item || !item.historico?.parcelas?.[parcelaKey]) return;

      const parcela = item.historico.parcelas[parcelaKey];
      const basePath = item.ehLegado
        ? `${RAIZ}/${item.pasta}/historico/parcelas/${parcelaKey}`
        : `${RAIZ}/${item.pasta}/contratos/${item.idContrato}/historico/parcelas/${parcelaKey}`;

      const atualizado = {
        ...parcela,
        pago: Boolean(marcarComoPaga),
        status: marcarComoPaga ? "PAGA" : "PENDENTE",
        pagoEm: marcarComoPaga ? new Date().toISOString() : ""
      };

      try {
        await set(ref(db, basePath), atualizado);
        item.historico.parcelas[parcelaKey] = atualizado;
        // Atualiza também a tela de histórico caso o mesmo contrato esteja aberto
        if (contratoHistoricoDados && contratoHistoricoDados.pasta === item.pasta && contratoHistoricoDados.idContrato === item.idContrato) {
          if (contratoHistoricoDados.historico?.parcelas) {
            contratoHistoricoDados.historico.parcelas[parcelaKey] = atualizado;
          }
          if (telaAtual === "telaContrato" && passoContratoAtual === "PARCELAS") {
            renderizarParcelasContrato();
          }
        }
        adminConfirmacaoParcelaKey = "";
        renderizarContratosAdminParcelas();
        mostrarToast(marcarComoPaga ? "Parcela marcada como paga!" : "Parcela reaberta como pendente!", "sucesso");
      } catch (e) {
        mostrarToast("Erro ao atualizar parcela: " + (e?.message || "tente novamente."), "erro");
      }
    };

    window.alterarSenhaAdmin = async () => {
      const atual = document.getElementById("adminSenhaAtual").value;
      const nova = document.getElementById("adminSenhaNova").value;
      const conf = document.getElementById("adminSenhaNovaConf").value;
      const msg = document.getElementById("adminMsgSenha");
      const btn = document.getElementById("btnAlterarSenhaAdmin");

      msg.textContent = "";
      if (!atual || !nova || !conf) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Preencha todos os campos de senha.";
        return;
      }
      if (nova.length < 6) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "A nova senha precisa ter no mínimo 06 caracteres.";
        return;
      }
      if (nova !== conf) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "A confirmação da nova senha não confere.";
        return;
      }

      btn.disabled = true;
      btn.textContent = "Atualizando senha...";
      try {
        if (!adminAuthCache) {
          const snap = await get(ref(db, `${CONFIG_SISTEMA}/adminAuth`));
          adminAuthCache = snap.exists() ? snap.val() : null;
        }
        if (!adminAuthCache || !adminAuthCache.hash || !adminAuthCache.salt) {
          msg.className = "text-xs font-semibold text-rose-400";
          msg.textContent = "Não foi possível validar a senha atual. Verifique sua conexão e tente novamente.";
          return;
        }
        const hashAtual = await gerarHashSenhaAdmin(atual, adminAuthCache.salt);
        if (!comparacaoSeguraTexto(hashAtual, adminAuthCache.hash)) {
          msg.className = "text-xs font-semibold text-rose-400";
          msg.textContent = "Senha atual incorreta.";
          return;
        }
        const novoSalt = gerarSaltAleatorio();
        const novoHash = await gerarHashSenhaAdmin(nova, novoSalt);
        const novoAuth = {
          algoritmo: "SHA-256",
          salt: novoSalt,
          hash: novoHash,
          atualizadoEm: new Date().toISOString()
        };
        await set(ref(db, `${CONFIG_SISTEMA}/adminAuth`), novoAuth);
        adminAuthCache = novoAuth;
        document.getElementById("adminSenhaAtual").value = "";
        document.getElementById("adminSenhaNova").value = "";
        document.getElementById("adminSenhaNovaConf").value = "";
        msg.className = "text-xs font-semibold text-emerald-400";
        msg.textContent = "✅ Senha do administrador atualizada na nuvem!";
        mostrarToast("Senha atualizada com sucesso!", "sucesso");
      } catch (e) {
        msg.className = "text-xs font-semibold text-rose-400";
        msg.textContent = "Erro ao atualizar senha: " + (e?.message || "tente novamente.");
      } finally {
        btn.disabled = false;
        btn.textContent = "🔒 Atualizar senha na nuvem";
      }
    };

    // Fecha os modais do administrador ao pressionar Esc
    document.addEventListener("keydown", (ev) => {
      if (ev.key !== "Escape") return;
      const modalPainel = document.getElementById("modalAdminPainel");
      const modalAuth = document.getElementById("modalAdminAuth");
      if (modalPainel && !modalPainel.classList.contains("hidden")) {
        window.fecharModalAdminPainel();
      } else if (modalAuth && !modalAuth.classList.contains("hidden")) {
        window.fecharModalAdminAuth();
      }
    });

    // ================= INICIALIZAÇÃO =================
    atualizarManifestPwa();
    atualizarBarraInferior();
    carregarConfigSistemaDaNuvem();
    carregarFotoPerfilDataUrl();
  </script>
</body>
</html>

