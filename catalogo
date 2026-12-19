<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>tarcilinda cookies — cardápio da semana</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cormorant Garamond (Serif) + Inter (Sans-serif) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            cream: '#FDF8F5',
            creamDark: '#FAF3EE',
            espresso: '#3E2723',
            espressoSoft: '#5D4037',
            blush: '#F3D1DC',
            blushDark: '#E8B4BC',
            blushDeep: '#C98A95',
          },
          fontFamily: {
            serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sans: ['"Inter"', 'system-ui', 'sans-serif'],
          },
          boxShadow: {
            soft: '0 8px 24px -6px rgba(62, 39, 35, 0.08)',
            card: '0 4px 16px -4px rgba(62, 39, 35, 0.06)',
          }
        }
      }
    };
  </script>

  <style>
    html {
      scroll-behavior: smooth;
      background-color: #FDF8F5;
    }
    body {
      font-family: 'Inter', system-ui, sans-serif;
      color: #3E2723;
      background-color: #FDF8F5;
      -webkit-tap-highlight-color: transparent;
    }
    /* Custom subtle scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #FAF3EE;
    }
    ::-webkit-scrollbar-thumb {
      background: #E8B4BC;
      border-radius: 9999px;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-cream text-espresso selection:bg-blush selection:text-espresso">

  <!-- Top Notice Banner -->
  <div class="bg-blush/60 border-b border-blushDark/50 text-espresso text-xs sm:text-sm py-2 px-4 text-center font-normal tracking-wide lowercase">
    pedidos abertos • retirada ou entrega em joão pessoa • pagamento via pix
  </div>

  <!-- Sticky Header -->
  <header class="sticky top-0 z-30 bg-cream/95 backdrop-blur-md border-b border-espresso/10">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">
      <div class="flex flex-col">
        <a href="#" class="font-serif text-2xl sm:text-3xl font-semibold tracking-tight text-espresso leading-none lowercase">
          tarcilinda cookies
        </a>
        <div class="flex items-center gap-2 mt-1">
          <span class="inline-block w-1.5 h-1.5 rounded-full bg-blushDeep"></span>
          <span class="text-[11px] sm:text-xs text-espressoSoft tracking-wider lowercase font-medium">
            cardápio da semana
          </span>
        </div>
      </div>

      <!-- Cart Button -->
      <button
        id="openCartBtn"
        aria-label="Abrir carrinho"
        class="relative flex items-center gap-2 bg-espresso text-cream px-3.5 py-2 sm:px-4 sm:py-2.5 rounded-full shadow-soft hover:bg-espressoSoft active:scale-95 transition-all cursor-pointer"
      >
        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 sm:w-5 sm:h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
          <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
        </svg>
        <span class="text-xs sm:text-sm font-medium lowercase hidden sm:inline">sacola</span>
        <span
          id="cartCountBadge"
          class="bg-blush text-espresso text-[11px] font-semibold min-w-[20px] h-5 px-1.5 rounded-full flex items-center justify-center leading-none"
        >
          0
        </span>
      </button>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-10">

    <!-- Editorial Intro -->
    <section class="text-center max-w-xl mx-auto mb-8 sm:mb-10">
      <p class="font-serif italic text-blushDeep text-lg sm:text-xl mb-1 lowercase">
        feitos artesanalmente em joão pessoa
      </p>
      <h1 class="font-serif text-3xl sm:text-4xl font-semibold text-espresso leading-tight lowercase mb-3">
        escolha seus sabores favoritos da semana
      </h1>
      <p class="text-sm text-espressoSoft leading-relaxed lowercase">
        adicione à sacola e finalize direto no whatsapp — seu pedido já vai prontinho, só para confirmar o pix ♡
      </p>
    </section>

    <!-- Category Filter Pills -->
    <nav aria-label="Filtrar por categoria" class="flex items-center justify-start sm:justify-center gap-2 overflow-x-auto no-scrollbar pb-2 mb-6 sm:mb-8">
      <button data-filter="todos" class="filter-pill whitespace-nowrap px-4 py-2 rounded-full text-xs sm:text-sm font-medium lowercase transition-all border border-espresso bg-espresso text-cream shadow-sm">
        todos
      </button>
      <button data-filter="recheados" class="filter-pill whitespace-nowrap px-4 py-2 rounded-full text-xs sm:text-sm font-medium lowercase transition-all border border-espresso/15 bg-creamDark text-espresso hover:border-espresso/40">
        recheados
      </button>
      <button data-filter="tradicionais" class="filter-pill whitespace-nowrap px-4 py-2 rounded-full text-xs sm:text-sm font-medium lowercase transition-all border border-espresso/15 bg-creamDark text-espresso hover:border-espresso/40">
        tradicionais
      </button>
      <button data-filter="tortas" class="filter-pill whitespace-nowrap px-4 py-2 rounded-full text-xs sm:text-sm font-medium lowercase transition-all border border-espresso/15 bg-creamDark text-espresso hover:border-espresso/40">
        tortas
      </button>
    </nav>

    <!-- Product Catalog Grid -->
    <section id="catalogGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-5 sm:gap-6">
      <!-- Cards injected by JS -->
    </section>

    <!-- Empty state if filtered category has no items -->
    <div id="emptyState" class="hidden text-center py-14 px-4">
      <p class="font-serif text-2xl text-espresso lowercase mb-2">nenhum sabor disponível nessa categoria</p>
      <p class="text-sm text-espressoSoft lowercase">tente selecionar "todos" para ver o cardápio completo da semana.</p>
    </div>

  </main>

  <!-- Floating Bottom Cart Bar (Mobile friendly when cart has items) -->
  <div id="floatingCartBar" class="fixed bottom-4 inset-x-4 z-20 sm:hidden transition-all duration-300 translate-y-24 opacity-0 pointer-events-none">
    <button id="floatingCartBtn" class="w-full bg-espresso text-cream py-3.5 px-5 rounded-full shadow-lg flex items-center justify-between active:scale-[0.98] transition-transform">
      <div class="flex items-center gap-2.5">
        <span id="floatingCartCount" class="bg-blush text-espresso text-xs font-semibold w-6 h-6 rounded-full flex items-center justify-center">0</span>
        <span class="text-sm font-medium lowercase">ver seu pedido</span>
      </div>
      <span id="floatingCartTotal" class="text-sm font-semibold">R$ 0,00</span>
    </button>
  </div>

  <!-- Footer -->
  <footer class="border-t border-espresso/10 bg-creamDark/70 mt-12 py-8 px-4">
    <div class="max-w-4xl mx-auto flex flex-col items-center text-center gap-3">
      <p class="font-serif text-2xl font-semibold text-espresso lowercase">tarcilinda cookies</p>
      <p class="text-xs text-espressoSoft lowercase">
        joão pessoa, pb • pedidos sob encomenda & pronta entrega
      </p>
      <button
        id="openAdminBtn"
        class="mt-2 inline-flex items-center gap-1.5 text-[11px] text-espressoSoft/80 hover:text-espresso border border-espresso/15 hover:border-espresso/40 bg-cream px-3 py-1.5 rounded-full transition-colors lowercase cursor-pointer"
      >
        <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
          <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
        </svg>
        modo admin / editar cardápio da semana
      </button>
    </div>
  </footer>

  <!-- Toast Notification -->
  <div id="toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 bg-espresso text-cream text-xs sm:text-sm px-4 py-2.5 rounded-full shadow-lg flex items-center gap-2 transition-all duration-300 opacity-0 -translate-y-4 pointer-events-none lowercase">
    <span class="text-blush">♡</span>
    <span id="toastMessage">adicionado à sacola</span>
  </div>

  <!-- Slide-over Shopping Cart Modal -->
  <div id="cartOverlay" class="fixed inset-0 z-40 bg-espresso/40 backdrop-blur-[2px] opacity-0 pointer-events-none transition-opacity duration-300"></div>
  <aside
    id="cartDrawer"
    aria-label="Seu pedido"
    class="fixed top-0 right-0 z-50 h-full w-full max-w-md bg-cream shadow-2xl transform translate-x-full transition-transform duration-300 ease-out flex flex-col"
  >
    <!-- Drawer Header -->
    <div class="px-5 py-4 border-b border-espresso/10 flex items-center justify-between bg-creamDark/60">
      <div>
        <h2 class="font-serif text-2xl font-semibold text-espresso lowercase leading-none">seu pedido</h2>
        <p class="text-[11px] text-espressoSoft mt-1 lowercase">revise os itens antes de ir para o whatsapp</p>
      </div>
      <button id="closeCartBtn" aria-label="Fechar carrinho" class="p-2 rounded-full text-espresso hover:bg-blush/40 transition-colors cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Drawer Scrollable Content -->
    <div class="flex-1 overflow-y-auto px-5 py-4 space-y-5">
      <!-- Cart Items List -->
      <div id="cartItemsContainer" class="space-y-3">
        <!-- Injected by JS -->
      </div>

      <!-- Empty Cart State -->
      <div id="emptyCartMessage" class="text-center py-10 px-4">
        <div class="w-14 h-14 mx-auto mb-3 rounded-full bg-creamDark flex items-center justify-center text-espressoSoft">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-7 h-7" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
          </svg>
        </div>
        <p class="font-serif text-xl text-espresso lowercase mb-1">sua sacola está vazia</p>
        <p class="text-xs text-espressoSoft lowercase">escolha seus cookies favoritos no cardápio para começar.</p>
      </div>

      <!-- Customer Details Form (shown when cart has items) -->
      <form id="checkoutForm" class="hidden space-y-4 pt-4 border-t border-espresso/10">
        <h3 class="font-serif text-lg font-semibold text-espresso lowercase">detalhes para entrega</h3>

        <!-- Nome -->
        <div>
          <label for="customerName" class="block text-xs font-medium text-espressoSoft mb-1 lowercase">seu nome</label>
          <input
            type="text"
            id="customerName"
            placeholder="ex.: maria clara"
            class="w-full px-3.5 py-2.5 text-sm bg-white border border-espresso/15 rounded-xl focus:outline-none focus:border-blushDeep focus:ring-2 focus:ring-blush/50 text-espresso placeholder:text-espresso/35"
          />
        </div>

        <!-- Retirada ou Entrega -->
        <div>
          <span class="block text-xs font-medium text-espressoSoft mb-1.5 lowercase">como prefere receber?</span>
          <div class="grid grid-cols-2 gap-2">
            <label class="cursor-pointer">
              <input type="radio" name="deliveryType" value="retirada" checked class="peer sr-only" />
              <div class="text-center text-xs sm:text-sm py-2.5 px-3 rounded-xl border border-espresso/15 bg-white text-espressoSoft peer-checked:bg-espresso peer-checked:text-cream peer-checked:border-espresso transition-all lowercase font-medium">
                retirada
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="deliveryType" value="entrega" class="peer sr-only" />
              <div class="text-center text-xs sm:text-sm py-2.5 px-3 rounded-xl border border-espresso/15 bg-white text-espressoSoft peer-checked:bg-espresso peer-checked:text-cream peer-checked:border-espresso transition-all lowercase font-medium">
                entrega
              </div>
            </label>
          </div>
        </div>

        <!-- Endereço / Bairro (only visible if Entrega) -->
        <div id="addressFieldWrapper" class="hidden">
          <label for="customerAddress" class="block text-xs font-medium text-espressoSoft mb-1 lowercase">bairro e endereço em joão pessoa</label>
          <input
            type="text"
            id="customerAddress"
            placeholder="ex.: manaíra, rua ... nº ..."
            class="w-full px-3.5 py-2.5 text-sm bg-white border border-espresso/15 rounded-xl focus:outline-none focus:border-blushDeep focus:ring-2 focus:ring-blush/50 text-espresso placeholder:text-espresso/35"
          />
          <p class="text-[11px] text-espressoSoft/80 mt-1 lowercase">*taxa de entrega a confirmar pelo whatsapp.</p>
        </div>

        <!-- Observações -->
        <div>
          <label for="customerNotes" class="block text-xs font-medium text-espressoSoft mb-1 lowercase">observações (opcional)</label>
          <textarea
            id="customerNotes"
            rows="2"
            placeholder="ex.: horário preferido, recado para presente..."
            class="w-full px-3.5 py-2.5 text-sm bg-white border border-espresso/15 rounded-xl focus:outline-none focus:border-blushDeep focus:ring-2 focus:ring-blush/50 text-espresso placeholder:text-espresso/35 resize-none"
          ></textarea>
        </div>

        <!-- Pix reminder -->
        <div class="bg-blush/40 border border-blushDark/60 rounded-xl p-3 flex items-start gap-2.5">
          <span class="text-espresso text-base leading-none mt-0.5">✦</span>
          <p class="text-xs text-espresso leading-relaxed lowercase">
            o pagamento é feito via <strong>pix diretamente no whatsapp</strong>. ao clicar abaixo, enviaremos seu pedido completo e você receberá a chave pix para confirmar!
          </p>
        </div>
      </form>
    </div>

    <!-- Drawer Footer -->
    <div id="cartFooter" class="hidden border-t border-espresso/10 bg-creamDark/80 px-5 py-4 space-y-3">
      <div class="flex items-center justify-between">
        <span class="text-sm text-espressoSoft lowercase">subtotal do pedido</span>
        <span id="cartSubtotal" class="font-serif text-2xl font-bold text-espresso">R$ 0,00</span>
      </div>
      <button
        id="checkoutWhatsAppBtn"
        class="w-full bg-espresso hover:bg-espressoSoft active:scale-[0.99] text-cream font-medium py-3.5 px-4 rounded-full shadow-soft flex items-center justify-center gap-2 transition-all cursor-pointer lowercase text-sm sm:text-base"
      >
        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824z"/>
          <path d="M12 2C6.477 2 2 6.477 2 12c0 1.89.525 3.66 1.438 5.168L2.546 21.454l4.415-.876A9.96 9.96 0 0012 22c5.523 0 10-4.477 10-10S17.523 2 12 2zm0 18a7.963 7.963 0 01-4.065-1.11l-.292-.173-2.619.52.53-2.553-.19-.302A7.96 7.96 0 014 12c0-4.411 3.589-8 8-8s8 3.589 8 8-3.589 8-8 8z"/>
        </svg>
        finalizar pedido no whatsapp
      </button>
    </div>
  </aside>

  <!-- Admin Modal -->
  <div id="adminOverlay" class="fixed inset-0 z-50 bg-espresso/50 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="bg-cream border border-espresso/15 rounded-2xl shadow-2xl w-full max-w-lg max-h-[90vh] flex flex-col overflow-hidden">
      <div class="px-5 py-4 border-b border-espresso/10 bg-creamDark/80 flex items-center justify-between">
        <div>
          <h2 class="font-serif text-2xl font-semibold text-espresso lowercase leading-none">editar cardápio da semana</h2>
          <p class="text-[11px] text-espressoSoft mt-1 lowercase">salvo localmente neste navegador para facilitar seu controle</p>
        </div>
        <button id="closeAdminBtn" aria-label="Fechar admin" class="p-2 rounded-full text-espresso hover:bg-blush/40 transition-colors cursor-pointer">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div class="flex-1 overflow-y-auto px-5 py-4 space-y-5">
        <!-- WhatsApp Number -->
        <div>
          <label for="adminWhatsappInput" class="block text-xs font-medium text-espressoSoft mb-1 lowercase">número do whatsapp (somente números, com ddd e 55)</label>
          <input
            type="text"
            id="adminWhatsappInput"
            placeholder="5583999999999"
            class="w-full px-3.5 py-2 text-sm bg-white border border-espresso/15 rounded-xl focus:outline-none focus:border-blushDeep text-espresso"
          />
        </div>

        <!-- Products list -->
        <div class="space-y-3">
          <h3 class="text-xs font-semibold text-espresso lowercase tracking-wide">sabores (disponível / esgotado e preço)</h3>
          <div id="adminProductsList" class="space-y-2.5">
            <!-- Injected by JS -->
          </div>
        </div>
      </div>

      <div class="px-5 py-4 border-t border-espresso/10 bg-creamDark/80 flex items-center justify-between gap-3">
        <button id="resetAdminBtn" class="text-xs text-espressoSoft hover:text-espresso underline lowercase cursor-pointer">
          restaurar padrão
        </button>
        <button id="saveAdminBtn" class="bg-espresso hover:bg-espressoSoft text-cream text-sm font-medium px-5 py-2.5 rounded-full transition-colors lowercase cursor-pointer">
          salvar alterações
        </button>
      </div>
    </div>
  </div>

  <script>
    // Default catalog data
    const DEFAULT_WHATSAPP = '5583999999999';
    const DEFAULT_PRODUCTS = [
      {
        id: 'chocochips',
        name: 'chocochips',
        category: 'tradicionais',
        price: 9.00,
        badge: '100g massa',
        description: 'massa tradicional amanteigada com gotas de chocolate meio amargo.',
        available: true,
        accent: '#E8D5C4',
        icon: 'cookie-classic'
      },
      {
        id: 'cacau-black',
        name: 'cacau black',
        category: 'recheados',
        price: 10.00,
        badge: '100g massa + 30g recheio',
        description: 'massa de cacau black com recheio cremoso de chocolate branco.',
        available: true,
        accent: '#3E2723',
        icon: 'cookie-dark'
      },
      {
        id: 'maracuja',
        name: 'maracujá',
        category: 'recheados',
        price: 15.00,
        badge: '100g massa + 30g recheio',
        description: 'massa de cacau black com brigadeiro de maracujá e cobertura.',
        available: true,
        accent: '#D9A73E',
        icon: 'cookie-maracuja'
      },
      {
        id: 'ovomaltine',
        name: 'ovomaltine',
        category: 'recheados',
        price: 15.00,
        badge: '100g massa + 30g recheio',
        description: 'massa tradicional com creme de ovomaltine, rocks e flocos crocantes.',
        available: true,
        accent: '#8D5B4C',
        icon: 'cookie-ovomaltine'
      },
      {
        id: 'biscoff',
        name: 'biscoff',
        category: 'recheados',
        price: 17.00,
        badge: '100g massa + 30g recheio',
        description: 'massa tradicional com creme lotus biscoff, biscoito e flor de sal.',
        available: true,
        accent: '#C68642',
        icon: 'cookie-biscoff'
      },
      {
        id: 'torta-nutella',
        name: 'torta cookie de nutella 20cm',
        category: 'tortas',
        price: 115.00,
        badge: 'rende 10 fatias generosas',
        description: 'massa tradicional com gotas de chocolate e recheio de nutella.',
        available: true,
        accent: '#6F4E37',
        icon: 'cookie-pie'
      }
    ];

    const STORAGE_KEY_PRODUCTS = 'tarcilinda_products_v1';
    const STORAGE_KEY_WHATSAPP = 'tarcilinda_whatsapp_v1';
    const STORAGE_KEY_CART = 'tarcilinda_cart_v1';

    // State
    let products = [];
    let whatsappNumber = DEFAULT_WHATSAPP;
    let cart = [];
    let activeFilter = 'todos';

    // Load from localStorage safely
    function loadState() {
      try {
        const savedProducts = localStorage.getItem(STORAGE_KEY_PRODUCTS);
        products = savedProducts ? JSON.parse(savedProducts) : JSON.parse(JSON.stringify(DEFAULT_PRODUCTS));
      } catch (e) {
        products = JSON.parse(JSON.stringify(DEFAULT_PRODUCTS));
      }

      try {
        const savedWa = localStorage.getItem(STORAGE_KEY_WHATSAPP);
        whatsappNumber = savedWa && savedWa.trim() ? savedWa.trim() : DEFAULT_WHATSAPP;
      } catch (e) {
        whatsappNumber = DEFAULT_WHATSAPP;
      }

      try {
        const savedCart = localStorage.getItem(STORAGE_KEY_CART);
        cart = savedCart ? JSON.parse(savedCart) : [];
      } catch (e) {
        cart = [];
      }
    }

    function saveCart() {
      try {
        localStorage.setItem(STORAGE_KEY_CART, JSON.stringify(cart));
      } catch (e) {}
    }

    function formatBRL(value) {
      return Number(value).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    // Illustrative SVG cookie art tailored per flavor
    function getCookieArtwork(product) {
      if (product.icon === 'cookie-dark') {
        return `
          <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
            <rect width="200" height="130" fill="#F6ECE6"/>
            <ellipse cx="100" cy="70" rx="54" ry="44" fill="#2A1B18" opacity="0.12"/>
            <circle cx="100" cy="64" r="46" fill="#2D1E1B"/>
            <circle cx="100" cy="64" r="42" fill="#362420"/>
            <ellipse cx="100" cy="64" rx="22" ry="18" fill="#FDF8F5" opacity="0.95"/>
            <circle cx="80" cy="48" r="5" fill="#1C1210"/>
            <circle cx="122" cy="50" r="4.5" fill="#1C1210"/>
            <circle cx="75" cy="76" r="4" fill="#1C1210"/>
            <circle cx="120" cy="80" r="5" fill="#1C1210"/>
            <circle cx="100" cy="90" r="3.5" fill="#1C1210"/>
          </svg>`;
      }
      if (product.icon === 'cookie-maracuja') {
        return `
          <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
            <rect width="200" height="130" fill="#F6EDE4"/>
            <ellipse cx="100" cy="70" rx="54" ry="44" fill="#2A1B18" opacity="0.12"/>
            <circle cx="100" cy="64" r="46" fill="#2D1E1B"/>
            <path d="M72 58 Q95 36 124 56 Q130 78 100 88 Q68 82 72 58Z" fill="#E8B931"/>
            <ellipse cx="98" cy="63" rx="18" ry="12" fill="#F2CB4D"/>
            <circle cx="90" cy="60" r="2.2" fill="#2D1E1B"/>
            <circle cx="105" cy="64" r="2.4" fill="#2D1E1B"/>
            <circle cx="97" cy="70" r="2" fill="#2D1E1B"/>
            <circle cx="110" cy="56" r="1.9" fill="#2D1E1B"/>
            <circle cx="82" cy="46" r="4.5" fill="#1C1210"/>
            <circle cx="124" cy="48" r="4" fill="#1C1210"/>
          </svg>`;
      }
      if (product.icon === 'cookie-ovomaltine') {
        return `
          <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
            <rect width="200" height="130" fill="#F8EFE8"/>
            <ellipse cx="100" cy="70" rx="54" ry="44" fill="#3E2723" opacity="0.1"/>
            <circle cx="100" cy="64" r="46" fill="#C99768"/>
            <circle cx="100" cy="64" r="41" fill="#D5A678"/>
            <ellipse cx="100" cy="64" rx="26" ry="20" fill="#5C3A21"/>
            <circle cx="88" cy="56" r="5" fill="#3E2723"/>
            <circle cx="108" cy="58" r="6" fill="#3E2723"/>
            <circle cx="96" cy="72" r="4.5" fill="#3E2723"/>
            <circle cx="114" cy="70" r="3.5" fill="#3E2723"/>
            <rect x="82" y="65" width="6" height="4" rx="1" fill="#E6C29F" transform="rotate(-15 82 65)"/>
            <rect x="102" y="48" width="5" height="4" rx="1" fill="#E6C29F" transform="rotate(20 102 48)"/>
          </svg>`;
      }
      if (product.icon === 'cookie-biscoff') {
        return `
          <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
            <rect width="200" height="130" fill="#F9F0E7"/>
            <ellipse cx="100" cy="70" rx="54" ry="44" fill="#3E2723" opacity="0.1"/>
            <circle cx="100" cy="64" r="46" fill="#D2A273"/>
            <circle cx="100" cy="64" r="40" fill="#DFB487"/>
            <ellipse cx="100" cy="66" rx="26" ry="18" fill="#B86B29"/>
            <rect x="80" y="38" width="40" height="22" rx="4" fill="#9E521C" transform="rotate(-12 100 49)"/>
            <rect x="84" y="42" width="32" height="14" rx="2" fill="#B36124" transform="rotate(-12 100 49)"/>
            <circle cx="88" cy="78" r="1.5" fill="#FFFFFF" opacity="0.9"/>
            <circle cx="104" cy="80" r="1.5" fill="#FFFFFF" opacity="0.9"/>
            <circle cx="114" cy="74" r="1.3" fill="#FFFFFF" opacity="0.9"/>
          </svg>`;
      }
      if (product.icon === 'cookie-pie') {
        return `
          <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
            <rect width="200" height="130" fill="#F6ECE6"/>
            <ellipse cx="100" cy="76" rx="64" ry="30" fill="#3E2723" opacity="0.12"/>
            <ellipse cx="100" cy="70" rx="60" ry="26" fill="#B88354"/>
            <ellipse cx="100" cy="64" rx="60" ry="26" fill="#D4A373"/>
            <ellipse cx="100" cy="64" rx="48" ry="19" fill="#4A2C1D"/>
            <path d="M58 64 Q100 48 142 64" stroke="#3E2723" stroke-width="2" fill="none" opacity="0.4"/>
            <circle cx="76" cy="58" r="4" fill="#2A1B18"/>
            <circle cx="118" cy="56" r="4.5" fill="#2A1B18"/>
            <circle cx="96" cy="68" r="4" fill="#2A1B18"/>
            <circle cx="128" cy="66" r="3.5" fill="#2A1B18"/>
            <circle cx="68" cy="68" r="3.5" fill="#2A1B18"/>
          </svg>`;
      }
      // default chocochips
      return `
        <svg viewBox="0 0 200 130" class="w-full h-full object-cover" aria-hidden="true">
          <rect width="200" height="130" fill="#FAF1EA"/>
          <ellipse cx="100" cy="70" rx="54" ry="44" fill="#3E2723" opacity="0.1"/>
          <circle cx="100" cy="64" r="46" fill="#D4A373"/>
          <circle cx="100" cy="64" r="41" fill="#DFB487"/>
          <circle cx="84" cy="48" r="6" fill="#3E2723"/>
          <circle cx="116" cy="52" r="5.5" fill="#3E2723"/>
          <circle cx="98" cy="66" r="6.5" fill="#3E2723"/>
          <circle cx="78" cy="74" r="5" fill="#3E2723"/>
          <circle cx="118" cy="78" r="5.5" fill="#3E2723"/>
          <circle cx="98" cy="88" r="4.5" fill="#3E2723"/>
        </svg>`;
    }

    // Render Catalog
    function renderCatalog() {
      const grid = document.getElementById('catalogGrid');
      const emptyState = document.getElementById('emptyState');

      const filtered = activeFilter === 'todos'
        ? products
        : products.filter(p => p.category === activeFilter);

      if (filtered.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');
      grid.innerHTML = filtered.map(product => {
        const isAvailable = product.available !== false;
        return `
          <article class="bg-white rounded-2xl overflow-hidden border border-espresso/10 shadow-card flex flex-col transition-all hover:shadow-soft ${isAvailable ? '' : 'opacity-65 grayscale-[30%]'}">
            <!-- Visual Header -->
            <div class="relative h-40 sm:h-44 w-full overflow-hidden bg-creamDark">
              ${getCookieArtwork(product)}
              <span class="absolute top-3 left-3 bg-cream/95 backdrop-blur-sm text-espresso text-[10px] sm:text-[11px] font-medium px-2.5 py-1 rounded-full border border-espresso/10 lowercase shadow-sm">
                ${product.badge}
              </span>
              ${!isAvailable ? `
                <div class="absolute inset-0 bg-espresso/45 backdrop-blur-[1px] flex items-center justify-center">
                  <span class="bg-cream text-espresso text-xs font-semibold px-4 py-1.5 rounded-full lowercase tracking-wide shadow">
                    esgotado nesta semana
                  </span>
                </div>
              ` : ''}
            </div>

            <!-- Content -->
            <div class="p-4 sm:p-5 flex-1 flex flex-col">
              <div class="flex items-start justify-between gap-2 mb-1.5">
                <h2 class="font-serif text-xl sm:text-2xl font-semibold text-espresso lowercase leading-snug">
                  ${product.name}
                </h2>
                <span class="text-sm sm:text-base font-semibold text-espresso whitespace-nowrap mt-0.5">
                  ${formatBRL(product.price)}
                </span>
              </div>

              <p class="text-xs sm:text-sm text-espressoSoft leading-relaxed lowercase mb-5 flex-1">
                ${product.description}
              </p>

              <button
                type="button"
                onclick="addToCart('${product.id}')"
                ${!isAvailable ? 'disabled' : ''}
                class="w-full py-2.5 px-4 rounded-full text-xs sm:text-sm font-medium lowercase transition-all flex items-center justify-center gap-1.5 ${
                  isAvailable
                    ? 'bg-espresso text-cream hover:bg-espressoSoft active:scale-[0.98] cursor-pointer shadow-sm'
                    : 'bg-espresso/15 text-espresso/50 cursor-not-allowed'
                }"
              >
                ${isAvailable ? `
                  <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                  </svg>
                  adicionar
                ` : 'indisponível'}
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    // Cart Actions
    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      if (!product || product.available === false) return;

      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.quantity += 1;
      } else {
        cart.push({ id: product.id, quantity: 1 });
      }
      saveCart();
      updateCartUI();
      showToast(`${product.name} adicionado à sacola`);
    }

    function updateQuantity(productId, delta) {
      const index = cart.findIndex(item => item.id === productId);
      if (index === -1) return;

      cart[index].quantity += delta;
      if (cart[index].quantity <= 0) {
        cart.splice(index, 1);
      }
      saveCart();
      updateCartUI();
    }

    function removeFromCart(productId) {
      cart = cart.filter(item => item.id !== productId);
      saveCart();
      updateCartUI();
    }

    function updateCartUI() {
      const container = document.getElementById('cartItemsContainer');
      const emptyMsg = document.getElementById('emptyCartMessage');
      const checkoutForm = document.getElementById('checkoutForm');
      const cartFooter = document.getElementById('cartFooter');
      const countBadge = document.getElementById('cartCountBadge');
      const subtotalEl = document.getElementById('cartSubtotal');
      const floatingBar = document.getElementById('floatingCartBar');
      const floatingCount = document.getElementById('floatingCartCount');
      const floatingTotal = document.getElementById('floatingCartTotal');

      // Clean up any items that no longer exist
      cart = cart.filter(item => products.some(p => p.id === item.id));

      const totalItems = cart.reduce((sum, item) => sum + item.quantity, 0);
      const subtotal = cart.reduce((sum, item) => {
        const product = products.find(p => p.id === item.id);
        return sum + (product ? product.price * item.quantity : 0);
      }, 0);

      countBadge.textContent = totalItems;
      floatingCount.textContent = totalItems;
      subtotalEl.textContent = formatBRL(subtotal);
      floatingTotal.textContent = formatBRL(subtotal);

      // Mobile floating bar visibility
      if (totalItems > 0) {
        floatingBar.classList.remove('translate-y-24', 'opacity-0', 'pointer-events-none');
      } else {
        floatingBar.classList.add('translate-y-24', 'opacity-0', 'pointer-events-none');
      }

      if (cart.length === 0) {
        container.innerHTML = '';
        emptyMsg.classList.remove('hidden');
        checkoutForm.classList.add('hidden');
        cartFooter.classList.add('hidden');
        return;
      }

      emptyMsg.classList.add('hidden');
      checkoutForm.classList.remove('hidden');
      cartFooter.classList.remove('hidden');

      container.innerHTML = cart.map(item => {
        const product = products.find(p => p.id === item.id);
        if (!product) return '';
        const itemTotal = product.price * item.quantity;
        return `
          <div class="flex items-center justify-between gap-3 bg-white p-3 rounded-xl border border-espresso/10">
            <div class="flex-1 min-w-0">
              <h4 class="font-serif text-lg font-semibold text-espresso lowercase leading-tight truncate">${product.name}</h4>
              <p class="text-xs text-espressoSoft mt-0.5">${formatBRL(product.price)} / unid.</p>
            </div>
            <div class="flex items-center gap-2">
              <div class="flex items-center bg-creamDark rounded-full border border-espresso/10">
                <button
                  type="button"
                  onclick="updateQuantity('${product.id}', -1)"
                  aria-label="Diminuir quantidade"
                  class="w-7 h-7 flex items-center justify-center text-espresso hover:bg-blush/40 rounded-full transition-colors cursor-pointer"
                >-</button>
                <span class="w-6 text-center text-xs font-semibold text-espresso">${item.quantity}</span>
                <button
                  type="button"
                  onclick="updateQuantity('${product.id}', 1)"
                  aria-label="Aumentar quantidade"
                  class="w-7 h-7 flex items-center justify-center text-espresso hover:bg-blush/40 rounded-full transition-colors cursor-pointer"
                >+</button>
              </div>
              <button
                type="button"
                onclick="removeFromCart('${product.id}')"
                aria-label="Remover item"
                class="p-1.5 text-espressoSoft/60 hover:text-red-700 transition-colors cursor-pointer"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.8">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    // Toast notification
    let toastTimer;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      const toastMessage = document.getElementById('toastMessage');
      toastMessage.textContent = msg;
      toast.classList.remove('opacity-0', '-translate-y-4');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', '-translate-y-4');
      }, 2200);
    }

    // Drawer Controls
    const cartDrawer = document.getElementById('cartDrawer');
    const cartOverlay = document.getElementById('cartOverlay');

    function openCart() {
      cartOverlay.classList.remove('opacity-0', 'pointer-events-none');
      cartDrawer.classList.remove('translate-x-full');
      document.body.style.overflow = 'hidden';
    }

    function closeCart() {
      cartOverlay.classList.add('opacity-0', 'pointer-events-none');
      cartDrawer.classList.add('translate-x-full');
      document.body.style.overflow = '';
    }

    document.getElementById('openCartBtn').addEventListener('click', openCart);
    document.getElementById('floatingCartBtn').addEventListener('click', openCart);
    document.getElementById('closeCartBtn').addEventListener('click', closeCart);
    cartOverlay.addEventListener('click', closeCart);

    // Filter Pills
    document.querySelectorAll('.filter-pill').forEach(btn => {
      btn.addEventListener('click', () => {
        activeFilter = btn.dataset.filter;
        document.querySelectorAll('.filter-pill').forEach(pill => {
          pill.classList.remove('bg-espresso', 'text-cream', 'border-espresso', 'shadow-sm');
          pill.classList.add('bg-creamDark', 'text-espresso', 'border-espresso/15');
        });
        btn.classList.remove('bg-creamDark', 'text-espresso', 'border-espresso/15');
        btn.classList.add('bg-espresso', 'text-cream', 'border-espresso', 'shadow-sm');
        renderCatalog();
      });
    });

    // Delivery / Pickup toggle
    document.querySelectorAll('input[name="deliveryType"]').forEach(radio => {
      radio.addEventListener('change', (e) => {
        const addrWrapper = document.getElementById('addressFieldWrapper');
        if (e.target.value === 'entrega') {
          addrWrapper.classList.remove('hidden');
        } else {
          addrWrapper.classList.add('hidden');
        }
      });
    });

    // WhatsApp Checkout
    document.getElementById('checkoutWhatsAppBtn').addEventListener('click', () => {
      if (cart.length === 0) return;

      const name = document.getElementById('customerName').value.trim();
      const deliveryType = document.querySelector('input[name="deliveryType"]:checked').value;
      const address = document.getElementById('customerAddress').value.trim();
      const notes = document.getElementById('customerNotes').value.trim();

      let subtotal = 0;
      const itemsLines = cart.map(item => {
        const product = products.find(p => p.id === item.id);
        if (!product) return '';
        const lineTotal = product.price * item.quantity;
        subtotal += lineTotal;
        return `• ${item.quantity}x ${product.name} — ${formatBRL(lineTotal)}`;
      }).filter(Boolean).join('\n');

      let message = `olá! gostaria de fazer um pedido na *tarcilinda cookies* ♡\n\n`;
      message += `*itens do pedido:*\n${itemsLines}\n\n`;
      message += `*subtotal:* ${formatBRL(subtotal)}\n`;
      if (name) {
        message += `*nome:* ${name}\n`;
      }
      message += `*modalidade:* ${deliveryType}`;
      if (deliveryType === 'entrega' && address) {
        message += `\n*endereço/bairro:* ${address}`;
      }
      if (notes) {
        message += `\n*observações:* ${notes}`;
      }
      message += `\n\naguardo a chave pix para confirmar!`;

      const cleanPhone = whatsappNumber.replace(/\D/g, '') || DEFAULT_WHATSAPP;
      const url = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
      window.open(url, '_blank', 'noopener,noreferrer');
    });

    // Admin Modal Logic
    const adminOverlay = document.getElementById('adminOverlay');
    const adminWhatsappInput = document.getElementById('adminWhatsappInput');
    const adminProductsList = document.getElementById('adminProductsList');

    function openAdmin() {
      adminWhatsappInput.value = whatsappNumber;
      adminProductsList.innerHTML = products.map((product, idx) => `
        <div class="flex items-center justify-between gap-2 bg-white p-3 rounded-xl border border-espresso/10">
          <div class="flex items-center gap-2.5 flex-1 min-w-0">
            <input
              type="checkbox"
              id="adminAvail_${idx}"
              data-idx="${idx}"
              ${product.available !== false ? 'checked' : ''}
              class="w-4 h-4 accent-[#3E2723] rounded cursor-pointer"
            />
            <label for="adminAvail_${idx}" class="text-xs sm:text-sm font-medium text-espresso lowercase truncate cursor-pointer">
              ${product.name}
            </label>
          </div>
          <div class="flex items-center gap-1">
            <span class="text-xs text-espressoSoft">R$</span>
            <input
              type="number"
              step="0.50"
              min="0"
              id="adminPrice_${idx}"
              data-idx="${idx}"
              value="${product.price.toFixed(2)}"
              class="w-20 px-2 py-1 text-xs sm:text-sm bg-creamDark border border-espresso/15 rounded-lg text-right text-espresso focus:outline-none focus:border-blushDeep"
            />
          </div>
        </div>
      `).join('');

      adminOverlay.classList.remove('hidden');
      adminOverlay.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function closeAdmin() {
      adminOverlay.classList.add('hidden');
      adminOverlay.classList.remove('flex');
      document.body.style.overflow = '';
    }

    document.getElementById('openAdminBtn').addEventListener('click', openAdmin);
    document.getElementById('closeAdminBtn').addEventListener('click', closeAdmin);
    adminOverlay.addEventListener('click', (e) => {
      if (e.target === adminOverlay) closeAdmin();
    });

    document.getElementById('saveAdminBtn').addEventListener('click', () => {
      const newWa = adminWhatsappInput.value.replace(/\D/g, '');
      if (newWa) {
        whatsappNumber = newWa;
        localStorage.setItem(STORAGE_KEY_WHATSAPP, whatsappNumber);
      }

      products = products.map((product, idx) => {
        const availEl = document.getElementById(`adminAvail_${idx}`);
        const priceEl = document.getElementById(`adminPrice_${idx}`);
        const parsedPrice = parseFloat(priceEl.value);
        return {
          ...product,
          available: availEl ? availEl.checked : product.available,
          price: !isNaN(parsedPrice) && parsedPrice >= 0 ? parsedPrice : product.price
        };
      });

      localStorage.setItem(STORAGE_KEY_PRODUCTS, JSON.stringify(products));
      renderCatalog();
      updateCartUI();
      closeAdmin();
      showToast('cardápio da semana atualizado!');
    });

    document.getElementById('resetAdminBtn').addEventListener('click', () => {
      products = JSON.parse(JSON.stringify(DEFAULT_PRODUCTS));
      whatsappNumber = DEFAULT_WHATSAPP;
      localStorage.removeItem(STORAGE_KEY_PRODUCTS);
      localStorage.removeItem(STORAGE_KEY_WHATSAPP);
      renderCatalog();
      updateCartUI();
      openAdmin();
      showToast('cardápio restaurado para o padrão');
    });

    // Init
    loadState();
    renderCatalog();
    updateCartUI();
  </script>
</body>
</html>
