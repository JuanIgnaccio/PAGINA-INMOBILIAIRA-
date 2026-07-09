<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Juan Ignacio Loria | Personal Shopper Inmobiliario CABA</title>
    <meta name="description" content="Especialista en búsqueda de alquileres en CABA para personas del interior. Búsqueda, auditoría, videos y revisión de papeles.">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        dark: '#0f172a',
                        darker: '#020617',
                        accent: '#10b981', // Verde esmeralda (confianza/legalidad)
                        accentHover: '#059669'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    
    <!-- FontAwesome para Íconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    
    <style>
        body { font-family: 'Inter', sans-serif; }
        /* Animación para el modal */
        .modal-enter { opacity: 0; transform: scale(0.9); }
        .modal-enter-active { opacity: 1; transform: scale(1); transition: all 0.3s ease-out; }
    </style>
</head>
<body class="bg-darker text-gray-200 antialiased relative">

    <!-- Header Fijo -->
    <header class="fixed w-full top-0 z-40 bg-darker/95 backdrop-blur-md border-b border-gray-800">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <div class="text-xl font-extrabold tracking-tight text-white">
                JUAN IGNACIO <span class="text-accent">LORIA</span>
                <span class="block text-xs text-gray-400 font-normal tracking-widest">PERSONAL SHOPPER INMOBILIARIO</span>
            </div>
            <div class="hidden md:flex gap-4">
                <a href="https://wa.me/5492317530883?text=Hola%20Juan%20Ignacio,%20necesito%20asesoramiento%20para%20alquilar%20en%20CABA." target="_blank" class="px-6 py-2 border border-gray-700 text-white font-semibold rounded-full hover:border-accent hover:text-accent transition-all duration-300">
                    <i class="fa-brands fa-whatsapp mr-2"></i> WhatsApp
                </a>
                <button onclick="openModal()" class="px-6 py-2 bg-accent text-darker font-bold rounded-full hover:bg-emerald-400 transition-all duration-300">
                    Dejanos tus datos
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 px-6 flex flex-col items-center justify-center text-center overflow-hidden border-b border-gray-800">
        <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-gray-800 via-darker to-darker -z-10"></div>
        
        <div class="max-w-4xl mx-auto">
            <div class="inline-block px-4 py-1.5 rounded-full border border-accent/30 bg-accent/10 text-accent font-semibold text-sm mb-6">
                Especialista en clientes del interior y exterior
            </div>
            <h1 class="text-5xl md:text-6xl font-extrabold text-white tracking-tight leading-tight mb-6">
                Mudate a CABA sin viajar <br class="hidden md:block" />
                <span class="text-transparent bg-clip-text bg-gradient-to-r from-accent to-emerald-300">hasta el día de la firma.</span>
            </h1>
            <p class="text-xl text-gray-400 mb-10 max-w-2xl mx-auto">
                No pierdas tiempo ni dinero en viajes inútiles. Yo recepciono tu pedido, busco el inmueble, lo audito con videos detallados y reviso todos los papeles por vos. <strong class="text-white">Vos solo viajás para ir a la inmobiliaria, pagar y firmar.</strong>
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                <a href="https://wa.me/5492317530883?text=Hola%20Juan%20Ignacio,%20necesito%20asesoramiento%20para%20alquilar%20en%20CABA." target="_blank" class="w-full sm:w-auto px-8 py-4 text-lg font-bold rounded-full text-darker bg-accent hover:bg-emerald-400 shadow-[0_0_20px_rgba(16,185,129,0.4)] transition-all duration-300">
                    Escribime ahora <i class="fa-solid fa-arrow-right ml-2"></i>
                </a>
                <button onclick="openModal()" class="w-full sm:w-auto px-8 py-4 text-lg font-bold rounded-full text-white bg-transparent border border-gray-600 hover:border-white transition-all duration-300">
                    O dejame tus datos
                </button>
            </div>
        </div>
    </section>

    <!-- Cómo es el Servicio -->
    <section class="py-24 bg-dark px-6">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">Un servicio integral, paso a paso</h2>
                <p class="text-gray-400 text-lg">Mi trabajo es ser tus ojos y tu escudo legal en Buenos Aires.</p>
            </div>
            
            <div class="grid md:grid-cols-4 gap-8">
                <!-- Paso 1 -->
                <div class="bg-darker p-8 rounded-2xl border border-gray-800 hover:border-accent transition-colors duration-300 relative group">
                    <div class="absolute top-0 right-0 p-4 text-6xl font-extrabold text-gray-800/50 group-hover:text-accent/10 transition-colors">1</div>
                    <div class="w-14 h-14 rounded-full bg-gray-800 flex items-center justify-center mb-6 text-accent text-2xl relative z-10">
                        <i class="fa-solid fa-comments"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-3 relative z-10">Entrevista Inicial</h3>
                    <p class="text-gray-400 text-sm relative z-10">Recepciono tus pedidos y evaluamos tu situación. Definimos qué tipo de departamento comprar o alquilar según tus necesidades y presupuesto.</p>
                </div>

                <!-- Paso 2 -->
                <div class="bg-darker p-8 rounded-2xl border border-gray-800 hover:border-accent transition-colors duration-300 relative group">
                    <div class="absolute top-0 right-0 p-4 text-6xl font-extrabold text-gray-800/50 group-hover:text-accent/10 transition-colors">2</div>
                    <div class="w-14 h-14 rounded-full bg-gray-800 flex items-center justify-center mb-6 text-accent text-2xl relative z-10">
                        <i class="fa-solid fa-video"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-3 relative z-10">Búsqueda y Video Tour</h3>
                    <p class="text-gray-400 text-sm relative z-10">Filtro el mercado y voy a visitar las propiedades elegidas. Te envío un video detallado y una auditoría del lugar para que lo veas como si estuvieras ahí.</p>
                </div>

                <!-- Paso 3 -->
                <div class="bg-darker p-8 rounded-2xl border border-gray-800 hover:border-accent transition-colors duration-300 relative group">
                    <div class="absolute top-0 right-0 p-4 text-6xl font-extrabold text-gray-800/50 group-hover:text-accent/10 transition-colors">3</div>
                    <div class="w-14 h-14 rounded-full bg-gray-800 flex items-center justify-center mb-6 text-accent text-2xl relative z-10">
                        <i class="fa-solid fa-file-signature"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-3 relative z-10">Asesoría en Papeles</h3>
                    <p class="text-gray-400 text-sm relative z-10">Con mi conocimiento técnico, te asesoro sobre toda la documentación que debés entregar, gestiono las garantías y reviso la letra chica del contrato.</p>
                </div>

                <!-- Paso 4 -->
                <div class="bg-darker p-8 rounded-2xl border border-gray-800 hover:border-accent transition-colors duration-300 relative group">
                    <div class="absolute top-0 right-0 p-4 text-6xl font-extrabold text-gray-800/50 group-hover:text-accent/10 transition-colors">4</div>
                    <div class="w-14 h-14 rounded-full bg-gray-800 flex items-center justify-center mb-6 text-accent text-2xl relative z-10">
                        <i class="fa-solid fa-key"></i>
                    </div>
                    <h3 class="text-xl font-bold text-white mb-3 relative z-10">Llegada y Firma</h3>
                    <p class="text-gray-400 text-sm relative z-10">Una vez que está todo aprobado y cerrado, lo único que tenés que hacer es viajar, presentarte en la inmobiliaria, pagar y firmar el contrato. Listo.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-darker border-t border-gray-800 py-12 text-center">
        <div class="mb-4">
            <span class="text-xl font-extrabold tracking-tight text-white">JUAN IGNACIO <span class="text-accent">LORIA</span></span>
        </div>
        <div class="text-gray-500 mb-6 flex flex-col sm:flex-row justify-center gap-4 sm:gap-8">
            <span><i class="fa-brands fa-whatsapp"></i> +54 9 2317 530883</span>
            <span><i class="fa-regular fa-envelope"></i> Loriajuanignacio1@gmail.com</span>
        </div>
        <p class="text-gray-600 text-sm">&copy; 2026. Todos los derechos reservados.</p>
    </footer>

    <!-- Botón Flotante de WhatsApp -->
    <a href="https://wa.me/5492317530883?text=Hola%20Juan%20Ignacio,%20estoy%20buscando%20alquilar%20en%20CABA%20y%20necesito%20tu%20servicio." target="_blank" class="fixed bottom-8 right-8 z-40 bg-[#25D366] text-white w-16 h-16 rounded-full flex items-center justify-center text-3xl shadow-[0_4px_14px_0_rgba(37,211,102,0.5)] hover:scale-110 transition-transform duration-300">
        <i class="fa-brands fa-whatsapp"></i>
    </a>

    <!-- CARTEL / MODAL DE CONTACTO -->
    <div id="contactModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center px-4 opacity-0 transition-opacity duration-300">
        <div class="bg-darker border border-gray-700 rounded-3xl w-full max-w-md p-8 relative transform scale-95 transition-transform duration-300" id="modalContent">
            <!-- Botón Cerrar -->
            <button onclick="closeModal()" class="absolute top-4 right-4 text-gray-400 hover:text-white transition-colors">
                <i class="fa-solid fa-xmark text-2xl"></i>
            </button>
            
            <h2 class="text-2xl font-bold text-white mb-2">Comencemos la búsqueda</h2>
            <p class="text-gray-400 text-sm mb-6">Dejame tus datos y me comunico con vos a la brevedad para armar tu perfil de búsqueda.</p>
            
            <!-- Formulario (Para que te lleguen al mail, podés conectar el "action" a un servicio gratuito como Formspree) -->
            <form action="mailto:Loriajuanignacio1@gmail.com" method="POST" enctype="text/plain" class="space-y-4">
                <div>
                    <label class="block text-sm font-medium text-gray-400 mb-1">Nombre Completo</label>
                    <input type="text" name="Nombre" required class="w-full bg-dark border border-gray-700 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-accent focus:ring-1 focus:ring-accent transition-colors" placeholder="Ej: Juan Pérez">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-400 mb-1">Correo Electrónico</label>
                    <input type="email" name="Email" required class="w-full bg-dark border border-gray-700 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-accent focus:ring-1 focus:ring-accent transition-colors" placeholder="tu@email.com">
                </div>
                <div>
                    <label class="block text-sm font-medium text-gray-400 mb-1">Número de Teléfono / WhatsApp</label>
                    <input type="tel" name="Telefono" required class="w-full bg-dark border border-gray-700 rounded-xl px-4 py-3 text-white focus:outline-none focus:border-accent focus:ring-1 focus:ring-accent transition-colors" placeholder="+54 9 ...">
                </div>
                <button type="submit" class="w-full bg-accent hover:bg-emerald-400 text-darker font-bold py-3.5 rounded-xl transition-colors mt-2">
                    Enviar mis datos
                </button>
            </form>
            <p class="text-xs text-center text-gray-500 mt-4">Tus datos están protegidos y solo se usan para contactarte.</p>
        </div>
    </div>

    <!-- Script para abrir/cerrar el modal -->
    <script>
        const modal = document.getElementById('contactModal');
        const modalContent = document.getElementById('modalContent');

        function openModal() {
            modal.classList.remove('hidden');
            // Pequeño timeout para permitir que el display:block se aplique antes de la opacidad
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modalContent.classList.remove('scale-95');
                modalContent.classList.add('scale-100');
            }, 10);
        }

        function closeModal() {
            modal.classList.add('opacity-0');
            modalContent.classList.remove('scale-100');
            modalContent.classList.add('scale-95');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 300);
        }

        // Cerrar modal haciendo clic afuera
        modal.addEventListener('click', (e) => {
            if (e.target === modal) {
                closeModal();
            }
        });
    </script>

</body>
</html>
