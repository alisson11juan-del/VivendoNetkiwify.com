# VivendoNetkiwify.com
```html
<!DOCTYPE html>
<html lang="pt-pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VIVER DE CONTEÚDO | Oficial</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Inter:wght@300;400;700;900&display=swap');
        body { background-color: #000; color: #fff; font-family: 'Inter', sans-serif; overflow-x: hidden; scroll-behavior: smooth; }
        .orbitron { font-family: 'Orbitron', sans-serif; }
        .blue-glow { box-shadow: 0 0 30px rgba(37, 99, 235, 0.4); }
        .money-item { position: fixed; pointer-events: none; opacity: 0.1; animation: moveMoney 12s linear infinite; z-index: 0; color: #3b82f6; }
        @keyframes moveMoney { 0% { transform: translateY(110vh) rotate(0deg); } 100% { transform: translateY(-10vh) rotate(360deg); } }
        .page { display: none; opacity: 0; transition: opacity 0.5s ease; }
        .page.active { display: block; opacity: 1; }
        .modal { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.9); z-index: 100; align-items: center; justify-content: center; padding: 20px; }
        .modal.active { display: flex; }
    </style>
</head>
<body>

    <div id="money-bg"></div>

    <!-- PÁGINA DE VENDAS -->
    <main id="landing-page" class="page active">
        <nav class="fixed w-full z-50 bg-black/80 backdrop-blur-md p-4 border-b border-blue-900/30 flex justify-between items-center px-8">
            <div class="orbitron text-lg text-blue-500 italic">VIVER DE CONTEÚDO</div>
            <div class="text-green-500 font-bold text-sm orbitron animate-pulse">HOJE: R$ 19,99</div>
        </nav>

        <header class="min-h-screen flex flex-col items-center justify-center text-center px-4 pt-20">
            <h1 class="orbitron text-5xl md:text-8xl font-black mb-6 tracking-tighter">DOMINE O <br><span class="text-blue-600">DIGITAL</span></h1>
            
            <div class="bg-blue-600/10 border border-blue-500/50 p-6 rounded-3xl mb-12 backdrop-blur-md">
                <span class="text-zinc-500 line-through mr-4 text-lg text-xs md:text-lg">De R$ 100,00</span>
                <span class="text-3xl md:text-5xl font-black text-white italic">R$ 19,99</span>
            </div>

            <div class="relative w-full max-w-4xl aspect-video rounded-3xl overflow-hidden border-2 border-blue-600 blue-glow mb-16 bg-slate-900">
                <!--  -->
                <img src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?auto=format&fit=crop&q=80&w=1200" class="w-full h-full object-cover opacity-50">
                <div class="absolute inset-0 flex items-center justify-center">
                    <button onclick="openModal('Inicia a tua Jornada', 'Por apenas R$ 19,99 vais ter acesso a todo o ecossistema necessário para faturares com conteúdo em 2026.')" class="w-20 h-20 bg-blue-600 rounded-full text-3xl hover:scale-110 transition flex items-center justify-center blue-glow">
                        <i class="fa-solid fa-play ml-1"></i>
                    </button>
                </div>
            </div>

            <!-- BOTÃO QUE LEVA AO CHECKOUT -->
            <button onclick="goToPage('checkout-page')" class="bg-blue-600 hover:bg-blue-500 px-16 py-8 rounded-2xl text-2xl font-black uppercase blue-glow transition-all">
                QUERO O MEU ACESSO AGORA
            </button>
        </header>
    </main>

    <!-- PÁGINA DE CHECKOUT -->
    <main id="checkout-page" class="page min-h-screen py-24 px-6">
        <div class="max-w-4xl mx-auto bg-zinc-900/50 border border-blue-900/30 p-8 md:p-16 rounded-[3rem] backdrop-blur-xl">
            <button onclick="goToPage('landing-page')" class="text-zinc-500 hover:text-white mb-8 transition font-bold uppercase text-xs">
                <i class="fa-solid fa-arrow-left"></i> Voltar
            </button>

            <h2 class="orbitron text-4xl font-black mb-10 italic">FINALIZAR <span class="text-blue-500">PAGAMENTO</span></h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <div class="space-y-6">
                    <p class="text-zinc-400">Estás a um passo de aceder à Plataforma Elite. Clica no botão abaixo para concluir o pagamento de forma segura via Kiwify.</p>
                    
                    <!-- 💡 COLA O TEU LINK DA KIWIFY AQUI ABAIXO -->
                    <a href="COLA_AQUI_O_TEU_LINK_DA_KIWIFY" class="block w-full text-center bg-green-600 hover:bg-green-500 py-6 rounded-2xl text-xl font-black uppercase transition-all shadow-xl shadow-green-500/20">
                        PAGAR COM PIX OU CARTÃO
                    </a>

                    <div class="flex items-center gap-4 p-4 bg-black/50 rounded-xl border border-zinc-800">
                        <i class="fa-solid fa-shield-halved text-green-500 text-2xl"></i>
                        <p class="text-[10px] text-zinc-500 uppercase font-bold tracking-widest">Pagamento 100% Protegido</p>
                    </div>
                </div>

                <div class="bg-blue-600/5 p-8 rounded-3xl border border-blue-500/20">
                    <h3 class="font-bold mb-4 italic uppercase">Resumo</h3>
                    <div class="flex justify-between mb-2 text-sm">
                        <span class="text-zinc-500">Produto</span>
                        <span>Viver de Conteúdo</span>
                    </div>
                    <div class="flex justify-between font-black text-2xl mt-4 pt-4 border-t border-zinc-800">
                        <span>Total:</span>
                        <span class="text-blue-500 italic">R$ 19,99</span>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <div id="modal" class="modal" onclick="closeModal()">
        <div class="bg-slate-900 p-10 rounded-3xl max-w-md w-full border border-blue-500 text-center shadow-2xl" onclick="event.stopPropagation()">
            <h2 id="m-title" class="orbitron text-2xl text-blue-500 mb-4 italic"></h2>
            <p id="m-text" class="text-zinc-300 mb-8"></p>
            <button onclick="closeModal()" class="w-full py-4 bg-blue-600 rounded-xl font-bold uppercase hover:bg-blue-500 transition">Continuar</button>
        </div>
    </div>

    <script>
        function goToPage(pageId) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(pageId).classList.add('active');
            window.scrollTo(0, 0);
        }
        function openModal(t, x) {
            document.getElementById('m-title').innerText = t;
            document.getElementById('m-text').innerText = x;
            document.getElementById('modal').classList.add('active');
        }
        function closeModal() { document.getElementById('modal').classList.remove('active'); }

        const bg = document.getElementById('money-bg');
        for(let i=0; i<30; i++) {
            const el = document.createElement('i');
            el.className = `fa-solid fa-dollar-sign money-item`;
            el.style.left = Math.random() * 100 + 'vw';
            el.style.animationDelay = Math.random() * 12 + 's';
            bg.appendChild(el);
        }
    </script>
</body>
</html>

```
