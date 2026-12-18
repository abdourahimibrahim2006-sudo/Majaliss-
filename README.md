```html
<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VocalSpace - Diffusion Audio en Direct</title>

  <!-- Chargement de Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Police Inter -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            darkBg: '#09090b',
            cardBg: '#121216',
            cardBorder: '#27272a',
            accent: '#8b5cf6',
            accentHover: '#7c3aed',
          },
        },
      },
    };
  </script>

  <style>
    body {
      background-color: #09090b;
      color: #f4f4f5;
      overflow-x: hidden;
    }

    /* Animations pour les ondes vocales */
    @keyframes voiceWave {
      0%, 100% {
        transform: scale(1);
        opacity: 0.7;
      }
      50% {
        transform: scale(1.22);
        opacity: 0.15;
      }
    }

    .speaking-ring {
      position: absolute;
      inset: -6px;
      border-radius: 9999px;
      border: 3px solid #8b5cf6;
      animation: voiceWave 1.3s ease-in-out infinite;
      pointer-events: none;
    }

    .speaking-ring-delay {
      position: absolute;
      inset: -12px;
      border-radius: 9999px;
      border: 2px solid #ec4899;
      animation: voiceWave 1.3s ease-in-out 0.4s infinite;
      pointer-events: none;
    }

    /* Secousse visuelle en cas d'erreur de validation */
    @keyframes shakeInput {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-6px); }
      40%, 80% { transform: translateX(6px); }
    }

    .animate-shake {
      animation: shakeInput 0.4s ease-in-out;
    }

    /* Barres d'égaliseur miniatures */
    @keyframes eqBar {
      0%, 100% { height: 4px; }
      50% { height: 16px; }
    }

    .eq-bar {
      width: 3px;
      background-color: #a78bfa;
      border-radius: 9999px;
      animation: eqBar 0.6s ease-in-out infinite;
    }

    .eq-bar:nth-child(2) { animation-delay: 0.15s; }
    .eq-bar:nth-child(3) { animation-delay: 0.3s; }
    .eq-bar:nth-child(4) { animation-delay: 0.1s; }

    /* Scrollbar discrète */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #09090b;
    }
    ::-webkit-scrollbar-thumb {
      background: #27272a;
      border-radius: 3px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3f3f46;
    }
  </style>
</head>

<body class="min-h-screen flex flex-col selection:bg-violet-500/30 selection:text-violet-200">
  <!-- Conteneur de notifications Toast -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Modale d'entrée pour saisir le vrai nom de l'auditeur -->
  <div id="join-name-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-[#121216] border border-zinc-800 rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <div class="flex items-center gap-3 mb-4">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-600 flex items-center justify-center text-white shadow-lg shadow-violet-600/20">
          <i data-lucide="user-check" class="w-5 h-5"></i>
        </div>
        <div>
          <h3 class="text-base font-bold text-white">Rejoindre la diffusion</h3>
          <p class="text-xs text-zinc-400">Salle <span id="modal-room-code" class="font-mono text-violet-400"></span></p>
        </div>
      </div>

      <p class="text-xs text-zinc-300 mb-4 leading-relaxed">
        Entrez votre vrai nom ou pseudo. Il apparaîtra en direct auprès de l'hôte et des participants dès votre entrée.
      </p>

      <div class="mb-4">
        <label for="listener-real-name-input" class="block text-xs font-medium text-zinc-400 mb-1.5">
          Votre nom ou pseudo <span class="text-rose-500">*</span>
        </label>
        <input
          type="text"
          id="listener-real-name-input"
          oninput="clearJoinModalError()"
          onkeydown="if (event.key === 'Enter') confirmListenerJoinWithName()"
          class="w-full bg-zinc-900 border border-zinc-700 focus:border-violet-500 focus:ring-1 focus:ring-violet-500 rounded-xl px-4 py-2.5 text-sm font-semibold text-white placeholder-zinc-500 outline-none transition-all"
          placeholder="Ex: Jean Dupont, Amina..."
        />
        <p id="join-modal-error" class="hidden text-xs text-rose-400 mt-1.5 flex items-center gap-1">
          <i data-lucide="alert-circle" class="w-3.5 h-3.5 shrink-0"></i>
          <span>Veuillez saisir votre nom pour rejoindre la salle.</span>
        </p>
      </div>

      <div class="flex items-center justify-end gap-2.5">
        <button
          type="button"
          onclick="closeJoinNameModal()"
          class="px-4 py-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-medium transition-colors cursor-pointer"
        >
          Annuler
        </button>
        <button
          type="button"
          onclick="confirmListenerJoinWithName()"
          class="px-5 py-2 rounded-xl bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:from-violet-500 hover:to-fuchsia-500 text-white text-xs font-semibold shadow-lg shadow-violet-600/25 transition-all flex items-center gap-1.5 cursor-pointer"
        >
          <i data-lucide="log-in" class="w-3.5 h-3.5"></i>
          <span>Entrer dans la salle</span>
        </button>
      </div>
    </div>
  </div>

  <!-- Barre de navigation supérieure -->
  <header class="sticky top-0 z-40 bg-[#09090b]/85 backdrop-blur-md border-b border-zinc-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
      <!-- Logo & Titre -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-600 flex items-center justify-center shadow-lg shadow-violet-600/20">
          <i data-lucide="radio" class="w-5 h-5 text-white"></i>
        </div>
        <div>
          <h1 class="font-bold text-lg tracking-tight text-white flex items-center gap-2">
            VocalSpace
            <span class="text-[10px] font-semibold uppercase tracking-wider px-2 py-0.5 rounded-full bg-violet-500/15 text-violet-400 border border-violet-500/20">
              Studio
            </span>
          </h1>
          <p class="text-xs text-zinc-400 hidden sm:block">
            Diffusion audio interactive &amp; Archivage
          </p>
        </div>
      </div>

      <!-- Sélecteur de Rôle (Hôte vs Auditeur) -->
      <div class="flex items-center bg-zinc-900 p-1 rounded-xl border border-zinc-800">
        <button
          type="button"
          id="role-host-btn"
          onclick="switchUserRole('host')"
          class="px-3 py-1.5 rounded-lg text-xs font-medium transition-all flex items-center gap-1.5 bg-violet-600 text-white shadow cursor-pointer"
        >
          <i data-lucide="crown" class="w-3.5 h-3.5"></i>
          <span>Mode Hôte</span>
        </button>
        <button
          type="button"
          id="role-listener-btn"
          onclick="switchUserRole('listener')"
          class="px-3 py-1.5 rounded-lg text-xs font-medium text-zinc-400 hover:text-white transition-all flex items-center gap-1.5 cursor-pointer"
        >
          <i data-lucide="headphones" class="w-3.5 h-3.5"></i>
          <span>Mode Auditeur</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Contenu Principal -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
    <!-- COLONNE GAUCHE (8 cols): Salle de Diffusion en Direct -->
    <section class="lg:col-span-8 flex flex-col gap-6">
      <!-- Carte d'en-tête de l'émission -->
      <div class="bg-[#121216] border border-zinc-800/90 rounded-2xl p-5 sm:p-6 shadow-xl relative overflow-hidden">
        <div id="live-glow" class="hidden absolute -top-24 -right-24 w-64 h-64 bg-violet-600/15 rounded-full blur-3xl pointer-events-none"></div>

        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-5">
          <div class="flex items-center gap-3 flex-wrap">
            <!-- Badge EN DIRECT / HORS LIGNE -->
            <div id="live-badge" class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-800/90 border border-zinc-700 text-zinc-400 text-xs font-bold tracking-wider uppercase">
              <span id="live-dot" class="w-2 h-2 rounded-full bg-zinc-500"></span>
              <span id="live-status-text">Hors ligne</span>
            </div>

            <!-- Minuteur de diffusion -->
            <div id="timer-badge" class="hidden inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-zinc-900 border border-zinc-800 text-zinc-300 text-xs font-mono">
              <i data-lucide="clock" class="w-3.5 h-3.5 text-violet-400"></i>
              <span id="broadcast-timer">00:00</span>
            </div>

            <!-- Badge Enregistrement Automatique -->
            <div id="rec-badge" class="hidden inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-rose-500/10 border border-rose-500/20 text-rose-400 text-xs font-medium">
              <span class="w-2 h-2 rounded-full bg-rose-500 animate-ping"></span>
              <span>REC Auto</span>
            </div>
          </div>

          <!-- Compteur de participants connectés -->
          <div class="flex items-center gap-2 text-sm text-zinc-400 bg-zinc-900/80 px-3 py-1.5 rounded-xl border border-zinc-800/80 self-start sm:self-auto">
            <i data-lucide="users" class="w-4 h-4 text-violet-400"></i>
            <span id="total-participants-count" class="font-semibold text-white">1</span>
            <span>connectés</span>
          </div>
        </div>

        <!-- Titre obligatoire de la room -->
        <div class="mb-5">
          <label for="room-title-input" class="block text-xs font-medium text-zinc-400 mb-1.5">
            Sujet de la diffusion en direct <span class="text-rose-500">*</span>
          </label>
          <input
            type="text"
            id="room-title-input"
            value=""
            oninput="clearTopicValidationError()"
            class="w-full bg-zinc-900/90 border border-zinc-800 focus:border-violet-500 focus:ring-1 focus:ring-violet-500 rounded-xl px-4 py-2.5 text-base sm:text-lg font-bold text-white placeholder-zinc-500 transition-all outline-none"
            placeholder="Ex: NOM DE L'AUDIO / SUJET DE LA SESSION..."
          />
          <p id="topic-error-msg" class="hidden text-xs text-rose-400 mt-1.5 font-medium flex items-center gap-1.5">
            <i data-lucide="alert-circle" class="w-3.5 h-3.5 shrink-0"></i>
            <span>Veuillez renseigner le sujet de l'émission avant de lancer le direct.</span>
          </p>
        </div>

        <!-- Barre de partage de lien de salle (Ouvert à tous) -->
        <div class="mb-5 bg-zinc-900/70 border border-zinc-800/90 rounded-xl p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-center gap-2.5 min-w-0 flex-1">
            <div class="w-9 h-9 rounded-lg bg-violet-500/15 border border-violet-500/25 flex items-center justify-center text-violet-400 shrink-0">
              <i data-lucide="link" class="w-4 h-4"></i>
            </div>
            <div class="min-w-0 flex-1">
              <div class="flex items-center gap-2">
                <span class="text-xs font-semibold text-white">Lien d'invitation du groupe</span>
                <span class="text-[10px] font-medium px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/25">
                  Accès libre
                </span>
              </div>
              <input
                type="text"
                id="share-room-url"
                readonly
                class="w-full bg-transparent text-xs text-zinc-400 font-mono truncate outline-none mt-0.5 select-all"
                value=""
              />
            </div>
          </div>

          <div class="flex items-center gap-2 shrink-0">
            <button
              type="button"
              onclick="copyRoomShareLink()"
              class="px-3 py-2 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-200 border border-zinc-700 text-xs font-medium transition-all flex items-center gap-1.5 cursor-pointer"
            >
              <i data-lucide="copy" class="w-3.5 h-3.5 text-violet-400"></i>
              <span>Copier le lien</span>
            </button>
            <button
              type="button"
              onclick="shareRoomLinkNative()"
              class="px-3 py-2 rounded-lg bg-violet-600/20 hover:bg-violet-600/30 text-violet-300 border border-violet-500/30 text-xs font-medium transition-all flex items-center gap-1.5 cursor-pointer"
            >
              <i data-lucide="share-2" class="w-3.5 h-3.5"></i>
              <span>Partager</span>
            </button>
          </div>
        </div>

        <!-- Visualiseur de spectre audio en temps réel + Contrôles principaux -->
        <div class="bg-zinc-950/90 border border-zinc-800/80 rounded-xl p-4 flex flex-col sm:flex-row items-center justify-between gap-4">
          <!-- Canvas Spectre Audio -->
          <div class="flex items-center gap-3 w-full sm:w-auto flex-1">
            <div class="w-10 h-10 rounded-lg bg-zinc-900 border border-zinc-800 flex items-center justify-center shrink-0">
              <i data-lucide="audio-waveform" class="w-5 h-5 text-violet-400"></i>
            </div>
            <div class="flex-1 h-12 bg-zinc-900/60 rounded-lg border border-zinc-800/60 overflow-hidden relative flex items-center justify-center">
              <canvas id="audio-visualizer" class="w-full h-full block"></canvas>
              <span id="visualizer-placeholder" class="absolute text-xs text-zinc-500 pointer-events-none">
                Spectre audio en attente du direct...
              </span>
            </div>
          </div>

          <!-- Boutons d'action de diffusion -->
          <div class="flex items-center gap-2.5 w-full sm:w-auto justify-end shrink-0">
            <button
              type="button"
              id="btn-start-live"
              onclick="startBroadcast()"
              class="w-full sm:w-auto px-5 py-2.5 rounded-xl bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:from-violet-500 hover:to-fuchsia-500 text-white font-semibold text-sm shadow-lg shadow-violet-600/25 transition-all flex items-center justify-center gap-2 cursor-pointer"
            >
              <i data-lucide="radio" class="w-4 h-4"></i>
              <span>Démarrer en direct</span>
            </button>
            <button
              type="button"
              id="btn-end-live"
              onclick="endAndSaveBroadcast()"
              class="hidden w-full sm:w-auto px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-semibold text-sm shadow-lg shadow-rose-600/25 transition-all flex items-center justify-center gap-2 cursor-pointer"
            >
              <i data-lucide="square" class="w-4 h-4 fill-current"></i>
              <span>Terminer &amp; Sauvegarder</span>
            </button>
          </div>
        </div>
      </div>

      <!-- Panneau des Demandes de Parole (Visible pour l'Hôte quand il y a des demandes) -->
      <div id="hand-raise-panel" class="hidden bg-gradient-to-r from-amber-500/10 via-violet-500/10 to-fuchsia-500/10 border border-amber-500/30 rounded-2xl p-4 sm:p-5 transition-all">
        <div class="flex items-center justify-between mb-3">
          <div class="flex items-center gap-2">
            <span class="w-8 h-8 rounded-lg bg-amber-500/20 text-amber-400 flex items-center justify-center animate-bounce">
              <i data-lucide="hand" class="w-4 h-4"></i>
            </span>
            <div>
              <h3 class="text-sm font-bold text-white">Demandes de prise de parole</h3>
              <p class="text-xs text-zinc-400">Accordez le microphone à un auditeur pour qu'il intervienne</p>
            </div>
          </div>
          <span id="requests-badge-count" class="px-2.5 py-0.5 rounded-full bg-amber-500/20 text-amber-300 text-xs font-bold">
            0
          </span>
        </div>
        <div id="hand-raise-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <!-- Injecté dynamiquement -->
        </div>
      </div>

      <!-- Section INTERVENANTS (Speakers) -->
      <div class="bg-[#121216] border border-zinc-800/90 rounded-2xl p-5 sm:p-6">
        <div class="flex items-center justify-between mb-5">
          <div class="flex items-center gap-2">
            <i data-lucide="mic" class="w-5 h-5 text-violet-400"></i>
            <h2 class="text-base font-bold text-white">Intervenants sur scène</h2>
            <span id="speakers-count" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-zinc-800 text-zinc-300">
              1
            </span>
          </div>
          <span class="text-xs text-zinc-500">Micro principal toujours actif</span>
        </div>

        <!-- Grille des intervenants -->
        <div id="speakers-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4 sm:gap-6">
          <!-- Injecté dynamiquement -->
        </div>
      </div>

      <!-- Section AUDITEURS EN LIGNE -->
      <div class="bg-[#121216] border border-zinc-800/90 rounded-2xl p-5 sm:p-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-5">
          <div class="flex items-center gap-2">
            <i data-lucide="headphones" class="w-5 h-5 text-zinc-400"></i>
            <h2 class="text-base font-bold text-white">Auditeurs en ligne</h2>
            <span id="listeners-count" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-zinc-800 text-zinc-300">
              0
            </span>
          </div>

          <div class="flex items-center gap-2 flex-wrap">
            <span class="text-[11px] text-zinc-500 hidden sm:inline">
              Les vrais auditeurs s'affichent avec leur nom via le lien
            </span>
            <!-- Bouton pour tester l'arrivée d'un auditeur invité -->
            <button
              type="button"
              onclick="simulateListenerJoin()"
              class="text-xs px-3 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 border border-zinc-700 transition-all inline-flex items-center gap-1.5 cursor-pointer"
            >
              <i data-lucide="user-plus" class="w-3.5 h-3.5 text-emerald-400"></i>
              <span>Tester auditeur invité</span>
            </button>

            <!-- Bouton de test pour faire lever la main -->
            <button
              type="button"
              id="btn-simulate-request"
              onclick="simulateRandomHandRaise()"
              class="text-xs px-3 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 border border-zinc-700 transition-all inline-flex items-center gap-1.5 cursor-pointer"
            >
              <i data-lucide="hand" class="w-3.5 h-3.5 text-amber-400"></i>
              <span>Tester main levée</span>
            </button>
          </div>
        </div>

        <!-- Grille des auditeurs en ligne -->
        <div id="listeners-grid" class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-6 gap-4">
          <!-- Injecté dynamiquement -->
        </div>
      </div>

      <!-- Barre de contrôle flottante/inférieure du participant actuel -->
      <div class="sticky bottom-4 z-30 bg-zinc-900/95 backdrop-blur-md border border-zinc-700/80 rounded-2xl p-3.5 sm:px-6 shadow-2xl flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-3 flex-1 min-w-[200px]">
          <div class="relative shrink-0">
            <div id="my-avatar-initials" class="w-10 h-10 rounded-full bg-gradient-to-tr from-violet-600 to-indigo-500 flex items-center justify-center font-bold text-sm text-white">
              VO
            </div>
            <span id="my-status-dot" class="absolute bottom-0 right-0 w-3 h-3 rounded-full bg-emerald-500 border-2 border-zinc-900"></span>
          </div>

          <div class="flex-1 max-w-xs">
            <div class="flex items-center gap-1.5">
              <input
                type="text"
                id="my-name-input"
                value="Vous"
                oninput="updateMyDisplayName(this.value)"
                class="bg-zinc-800/80 border border-zinc-700/80 focus:border-violet-500 rounded-lg px-2.5 py-1 text-sm font-semibold text-white placeholder-zinc-500 outline-none w-full"
                placeholder="Votre nom..."
              />
              <span id="my-role-badge" class="text-[10px] font-bold uppercase px-2 py-0.5 rounded bg-violet-500/20 text-violet-300 shrink-0">
                Hôte
              </span>
            </div>
            <p id="my-mic-status-text" class="text-xs text-zinc-400 mt-0.5">
              Micro principal actif · Prêt à diffuser
            </p>
          </div>
        </div>

        <!-- Contrôles dynamiques selon le statut (Intervenant vs Auditeur) -->
        <div id="my-controls-container" class="flex items-center gap-2.5">
          <!-- Injecté dynamiquement -->
        </div>
      </div>
    </section>

    <!-- COLONNE DROITE (4 cols): Historique des Diffusions & Replays -->
    <aside class="lg:col-span-4 flex flex-col gap-4">
      <div class="bg-[#121216] border border-zinc-800/90 rounded-2xl p-5 flex flex-col h-full max-h-[calc(100vh-6.5rem)] sticky top-20">
        <div class="flex items-center justify-between pb-4 border-b border-zinc-800/80">
          <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-lg bg-violet-500/15 border border-violet-500/25 flex items-center justify-center text-violet-400">
              <i data-lucide="history" class="w-4 h-4"></i>
            </div>
            <div>
              <h2 class="text-base font-bold text-white">Historique &amp; Replays</h2>
              <p class="text-xs text-zinc-400">Diffusions enregistrées</p>
            </div>
          </div>
          <span id="history-count" class="px-2.5 py-1 rounded-full bg-zinc-800 text-zinc-300 text-xs font-bold">
            0
          </span>
        </div>

        <!-- Liste défilante des enregistrements -->
        <div id="history-list" class="flex-1 overflow-y-auto py-4 space-y-3 pr-1">
          <!-- Injecté dynamiquement -->
        </div>
      </div>
    </aside>
  </main>

  <!-- Lecteur Audio Caché pour la lecture des replays -->
  <audio id="replay-audio-element" class="hidden"></audio>

  <script>
    // =========================================================================
    // 1. ÉTAT GLOBAL DE L'APPLICATION & SYNCHRONISATION TEMPS RÉEL
    // =========================================================================
    const STORAGE_KEY = 'vocalspace_broadcast_history_v2';
    const ROOM_SYNC_PREFIX = 'vocalspace_room_sync_';

    // Identifiant unique de cet onglet/appareil pour éviter les collisions entre onglets
    const localSessionId = 'user_' + Math.random().toString(36).substring(2, 10) + '_' + Date.now();
    let roomChannel = null;
    let presenceHeartbeatInterval = null;

    const state = {
      isLive: false,
      userRole: 'host', // 'host' ou 'listener'
      roomId: '',
      guestCounter: 0,
      startTime: null,
      elapsedSeconds: 0,
      timerInterval: null,
      simulationInterval: null,

      // État audio & Web Audio API
      hasRealMic: false,
      audioStream: null,
      audioContext: null,
      analyser: null,
      mediaRecorder: null,
      recordedChunks: [],
      visualizerFrameId: null,
      synthOscillator: null,

      // Suivi des intervenants ayant parlé durant la session actuelle
      sessionSpeakersLog: new Set(),

      // Nom personnalisé de l'utilisateur local
      customUserName: 'Vous',
      hasEnteredRealName: false,

      // Liste initiale : uniquement l'utilisateur local (aucun auditeur fictif pré-rempli)
      participants: [
        {
          id: localSessionId,
          name: 'Vous (Hôte)',
          role: 'speaker',
          isHost: true,
          isMe: true,
          isMuted: false,
          isSpeaking: false,
          handRaised: false,
          joined: true,
          avatarColor: 'from-violet-600 to-fuchsia-600',
          initials: 'VO',
          lastSeen: Date.now(),
        },
      ],

      // Historique des diffusions enregistrées
      history: [],
      currentlyPlayingId: null,
      isPlayingAudio: false,
    };

    const LISTENER_COLORS = [
      'from-emerald-500 to-teal-600',
      'from-amber-500 to-orange-600',
      'from-sky-500 to-blue-600',
      'from-pink-500 to-rose-600',
      'from-indigo-500 to-purple-600',
      'from-cyan-500 to-teal-600',
    ];

    function getMyParticipant() {
      return state.participants.find((p) => p.isMe);
    }

    function computeInitials(name) {
      const clean = (name || '').trim();
      if (!clean) return 'AU';
      const parts = clean.split(/\s+/).filter(Boolean);
      if (parts.length >= 2) {
        return (parts[0][0] + parts[1][0]).toUpperCase();
      }
      return clean.slice(0, 2).toUpperCase();
    }

    // =========================================================================
    // 2. INITIALISATION AU CHARGEMENT & SYNCHRONISATION MULTI-ONGLETS
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      initRoomLinkAndParams();
      initRealtimeRoomSync();
      loadHistoryFromStorage();
      renderAll();
      setupCanvasSize();
      window.addEventListener('resize', setupCanvasSize);
      window.addEventListener('beforeunload', notifyParticipantLeaveSync);
      if (window.lucide) lucide.createIcons();
    });

    function initRoomLinkAndParams() {
      const params = new URLSearchParams(window.location.search);
      const existingRoom = params.get('room');
      const autoJoin = params.get('join') === '1';
      const topicParam = params.get('topic');

      state.roomId = existingRoom || 'VS-' + Math.random().toString(36).substring(2, 8).toUpperCase();

      if (topicParam) {
        const topicInput = document.getElementById('room-title-input');
        if (topicInput) topicInput.value = topicParam;
      }

      updateShareUrlDisplay();

      if (autoJoin) {
        switchUserRole('listener', true);
        openJoinNameModal();
      }
    }

    function initRealtimeRoomSync() {
      const channelName = ROOM_SYNC_PREFIX + state.roomId;

      if (typeof BroadcastChannel !== 'undefined') {
        roomChannel = new BroadcastChannel(channelName);
        roomChannel.onmessage = (event) => {
          handleIncomingSyncMessage(event.data);
        };
      }

      window.addEventListener('storage', (event) => {
        if (event.key === channelName + '_event' && event.newValue) {
          try {
            const payload = JSON.parse(event.newValue);
            handleIncomingSyncMessage(payload);
          } catch (e) {}
        }
      });

      // Charger les participants déjà actifs dans cette salle via localStorage
      loadActivePeersFromStorage();

      // Diffuser notre présence initiale et demander l'état de la salle
      broadcastSyncEvent({
        type: 'SYNC_REQUEST',
        senderId: localSessionId,
        participant: serializeMyParticipant(),
      });

      // Maintenir la présence à jour toutes les 4 secondes
      presenceHeartbeatInterval = setInterval(() => {
        const me = getMyParticipant();
        if (me && me.joined) {
          me.lastSeen = Date.now();
          persistParticipantToRoomStorage(me);
          broadcastSyncEvent({
            type: 'PARTICIPANT_UPSERT',
            senderId: localSessionId,
            participant: serializeMyParticipant(),
          });
        }
        pruneStaleRemoteParticipants();
      }, 4000);
    }

    function serializeMyParticipant() {
      const me = getMyParticipant();
      if (!me) return null;
      return {
        id: me.id,
        name: me.name,
        role: me.role,
        isHost: me.isHost,
        isMuted: me.isMuted,
        isSpeaking: me.isSpeaking,
        handRaised: me.handRaised,
        joined: me.joined,
        avatarColor: me.avatarColor,
        initials: me.initials,
        lastSeen: Date.now(),
      };
    }

    function broadcastSyncEvent(payload) {
      if (!payload || !state.roomId) return;
      const channelName = ROOM_SYNC_PREFIX + state.roomId;
      const message = { ...payload, timestamp: Date.now(), nonce: Math.random() };

      if (roomChannel) {
        try {
          roomChannel.postMessage(message);
        } catch (e) {}
      }

      try {
        localStorage.setItem(channelName + '_event', JSON.stringify(message));
      } catch (e) {}
    }

    function persistParticipantToRoomStorage(participant) {
      if (!participant || !state.roomId) return;
      const storageKey = ROOM_SYNC_PREFIX + state.roomId + '_peers';
      try {
        const raw = localStorage.getItem(storageKey);
        const peers = raw ? JSON.parse(raw) : {};
        if (participant.joined) {
          peers[participant.id] = { ...participant, isMe: false, lastSeen: Date.now() };
        } else {
          delete peers[participant.id];
        }
        localStorage.setItem(storageKey, JSON.stringify(peers));
      } catch (e) {}
    }

    function loadActivePeersFromStorage() {
      const storageKey = ROOM_SYNC_PREFIX + state.roomId + '_peers';
      try {
        const raw = localStorage.getItem(storageKey);
        if (!raw) return;
        const peers = JSON.parse(raw);
        const now = Date.now();
        Object.values(peers).forEach((peer) => {
          if (peer && peer.id !== localSessionId && peer.joined && now - (peer.lastSeen || 0) < 20000) {
            upsertRemoteParticipant(peer, false);
          }
        });
      } catch (e) {}
    }

    function pruneStaleRemoteParticipants() {
      const now = Date.now();
      const beforeCount = state.participants.length;
      state.participants = state.participants.filter((p) => {
        if (p.isMe || p.isSimulated) return true;
        return now - (p.lastSeen || now) < 20000;
      });
      if (state.participants.length !== beforeCount) {
        renderAll();
      }
    }

    function notifyParticipantLeaveSync() {
      const me = getMyParticipant();
      if (!me) return;
      me.joined = false;
      persistParticipantToRoomStorage(me);
      broadcastSyncEvent({
        type: 'PARTICIPANT_LEAVE',
        senderId: localSessionId,
        userId: localSessionId,
      });
    }

    function upsertRemoteParticipant(remoteData, announce = true) {
      if (!remoteData || remoteData.id === localSessionId) return;
      const existing = state.participants.find((p) => p.id === remoteData.id);

      if (!remoteData.joined) {
        if (existing) {
          state.participants = state.participants.filter((p) => p.id !== remoteData.id);
          renderAll();
        }
        return;
      }

      if (existing) {
        const wasHandRaised = existing.handRaised;
        Object.assign(existing, {
          ...remoteData,
          isMe: false,
          lastSeen: Date.now(),
        });
        if (!wasHandRaised && existing.handRaised && state.userRole === 'host') {
          showToast(`${existing.name} demande la parole !`, 'warning');
        }
      } else {
        state.participants.push({
          ...remoteData,
          isMe: false,
          lastSeen: Date.now(),
        });
        if (announce) {
          showToast(`${remoteData.name} a rejoint la diffusion en ligne.`, 'info');
        }
      }

      if (state.isLive && remoteData.role === 'speaker') {
        state.sessionSpeakersLog.add(remoteData.name);
      }
      renderAll();
    }

    function handleIncomingSyncMessage(msg) {
      if (!msg || msg.senderId === localSessionId) return;

      switch (msg.type) {
        case 'SYNC_REQUEST': {
          if (msg.participant && msg.participant.joined) {
            upsertRemoteParticipant(msg.participant, true);
          }
          const me = getMyParticipant();
          if (me && me.joined) {
            broadcastSyncEvent({
              type: 'PARTICIPANT_UPSERT',
              senderId: localSessionId,
              participant: serializeMyParticipant(),
            });
          }
          if (state.isLive && state.userRole === 'host') {
            const topicInput = document.getElementById('room-title-input');
            broadcastSyncEvent({
              type: 'ROOM_LIVE_STATE',
              senderId: localSessionId,
              isLive: true,
              topic: topicInput ? topicInput.value.trim() : '',
            });
          }
          break;
        }
        case 'PARTICIPANT_UPSERT': {
          if (msg.participant) {
            upsertRemoteParticipant(msg.participant, true);
          }
          break;
        }
        case 'PARTICIPANT_LEAVE': {
          const leaving = state.participants.find((p) => p.id === msg.userId);
          if (leaving) {
            state.participants = state.participants.filter((p) => p.id !== msg.userId);
            renderAll();
            showToast(`${leaving.name} a quitté la diffusion.`, 'info');
          }
          break;
        }
        case 'HOST_GRANT_MIC': {
          if (msg.targetUserId === localSessionId) {
            const me = getMyParticipant();
            if (me) {
              me.joined = true;
              me.role = 'speaker';
              me.handRaised = false;
              me.isMuted = false;
              me.isSpeaking = state.isLive;
              persistParticipantToRoomStorage(me);
              broadcastSyncEvent({
                type: 'PARTICIPANT_UPSERT',
                senderId: localSessionId,
                participant: serializeMyParticipant(),
              });
              renderAll();
              showToast("L'hôte vous a accordé le microphone ! Vous êtes sur scène.", 'success');
            }
          }
          break;
        }
        case 'HOST_REVOKE_MIC': {
          if (msg.targetUserId === localSessionId) {
            const me = getMyParticipant();
            if (me && !me.isHost) {
              me.role = 'listener';
              me.isMuted = true;
              me.isSpeaking = false;
              me.handRaised = false;
              persistParticipantToRoomStorage(me);
              broadcastSyncEvent({
                type: 'PARTICIPANT_UPSERT',
                senderId: localSessionId,
                participant: serializeMyParticipant(),
              });
              renderAll();
              showToast("L'hôte a retiré votre microphone.", 'info');
            }
          }
          break;
        }
        case 'HOST_DECLINE_HAND': {
          if (msg.targetUserId === localSessionId) {
            const me = getMyParticipant();
            if (me) {
              me.handRaised = false;
              persistParticipantToRoomStorage(me);
              broadcastSyncEvent({
                type: 'PARTICIPANT_UPSERT',
                senderId: localSessionId,
                participant: serializeMyParticipant(),
              });
              renderAll();
              showToast("Votre demande de prise de parole a été refusée par l'hôte.", 'info');
            }
          }
          break;
        }
        case 'ROOM_LIVE_STATE': {
          if (msg.topic) {
            const topicInput = document.getElementById('room-title-input');
            if (topicInput && !topicInput.value.trim()) {
              topicInput.value = msg.topic;
            }
          }
          break;
        }
      }
    }

    // =========================================================================
    // MODALE DE SAISIE DU VRAI NOM DE L'AUDITEUR
    // =========================================================================
    function openJoinNameModal() {
      const modal = document.getElementById('join-name-modal');
      const input = document.getElementById('listener-real-name-input');
      const roomCodeEl = document.getElementById('modal-room-code');
      if (!modal || !input) return;

      if (roomCodeEl) roomCodeEl.textContent = state.roomId;

      if (state.customUserName && state.customUserName !== 'Vous') {
        input.value = state.customUserName;
      } else {
        input.value = '';
      }

      clearJoinModalError();
      modal.classList.remove('hidden');
      if (window.lucide) lucide.createIcons({ root: modal });
      setTimeout(() => input.focus(), 50);
    }

    function closeJoinNameModal() {
      const modal = document.getElementById('join-name-modal');
      if (modal) modal.classList.add('hidden');
    }

    function clearJoinModalError() {
      const input = document.getElementById('listener-real-name-input');
      const err = document.getElementById('join-modal-error');
      if (input) input.classList.remove('border-rose-500', 'ring-1', 'ring-rose-500', 'animate-shake');
      if (err) err.classList.add('hidden');
    }

    function confirmListenerJoinWithName() {
      const input = document.getElementById('listener-real-name-input');
      const err = document.getElementById('join-modal-error');
      const enteredName = input ? input.value.trim() : '';

      if (!enteredName) {
        if (input) {
          input.classList.remove('animate-shake');
          void input.offsetWidth;
          input.classList.add('border-rose-500', 'ring-1', 'ring-rose-500', 'animate-shake');
          input.focus();
        }
        if (err) err.classList.remove('hidden');
        return;
      }

      state.customUserName = enteredName;
      state.hasEnteredRealName = true;

      const bottomInput = document.getElementById('my-name-input');
      if (bottomInput) bottomInput.value = enteredName;

      const me = getMyParticipant();
      if (me) {
        const randomColor = LISTENER_COLORS[Math.floor(Math.random() * LISTENER_COLORS.length)];
        me.name = enteredName;
        me.initials = computeInitials(enteredName);
        me.avatarColor = randomColor;
        me.isHost = false;
        me.role = 'listener';
        me.isMuted = true;
        me.handRaised = false;
        me.joined = true;
        me.lastSeen = Date.now();

        const avatarEl = document.getElementById('my-avatar-initials');
        if (avatarEl) avatarEl.textContent = me.initials;

        persistParticipantToRoomStorage(me);
        broadcastSyncEvent({
          type: 'PARTICIPANT_UPSERT',
          senderId: localSessionId,
          participant: serializeMyParticipant(),
        });
      }

      closeJoinNameModal();
      renderAll();
      showToast(`${enteredName} a rejoint les auditeurs en ligne !`, 'success');
    }

    function updateShareUrlDisplay() {
      const shareInput = document.getElementById('share-room-url');
      if (!shareInput) return;

      const topicInput = document.getElementById('room-title-input');
      const topicVal = topicInput ? topicInput.value.trim() : '';

      try {
        const url = new URL(window.location.href);
        url.searchParams.set('room', state.roomId);
        url.searchParams.set('join', '1');
        if (topicVal) {
          url.searchParams.set('topic', topicVal);
        } else {
          url.searchParams.delete('topic');
        }
        shareInput.value = url.toString();
      } catch (e) {
        shareInput.value = `${window.location.origin || 'https://vocalspace.app'}/?room=${state.roomId}&join=1`;
      }
    }

    function copyRoomShareLink() {
      updateShareUrlDisplay();
      const shareInput = document.getElementById('share-room-url');
      if (!shareInput) return;

      shareInput.select();
      shareInput.setSelectionRange(0, 99999);
      try {
        document.execCommand('copy');
        showToast('Lien de la salle copié ! Partagez-le dans le groupe.', 'success');
      } catch (e) {
        showToast('Sélectionnez le lien ci-dessus pour le copier.', 'info');
      }
    }

    async function shareRoomLinkNative() {
      updateShareUrlDisplay();
      const shareInput = document.getElementById('share-room-url');
      const shareUrl = shareInput ? shareInput.value : '';
      const topicInput = document.getElementById('room-title-input');
      const title = (topicInput && topicInput.value.trim()) || 'VocalSpace - Diffusion Audio en Direct';

      if (navigator.share) {
        try {
          await navigator.share({
            title: title,
            text: `Rejoignez notre diffusion audio en direct sur VocalSpace (${state.roomId}) :`,
            url: shareUrl,
          });
          return;
        } catch (err) {
          if (err && err.name === 'AbortError') return;
        }
      }
      copyRoomShareLink();
    }

    function loadHistoryFromStorage() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          state.history = parsed.map((item) => ({
            ...item,
            audioUrl: null,
          }));
        }
      } catch (e) {
        console.warn("Impossible de charger l'historique localStorage:", e);
      }
    }

    function saveHistoryToStorage() {
      try {
        const serializable = state.history.map(({ audioUrl, ...rest }) => rest);
        localStorage.setItem(STORAGE_KEY, JSON.stringify(serializable));
      } catch (e) {
        console.warn('Erreur de sauvegarde localStorage:', e);
      }
    }

    // =========================================================================
    // 3. GESTION DE LA DIFFUSION EN DIRECT (DÉMARRER / TERMINER)
    // =========================================================================
    function clearTopicValidationError() {
      const topicInput = document.getElementById('room-title-input');
      const errorMsg = document.getElementById('topic-error-msg');
      if (topicInput) {
        topicInput.classList.remove('border-rose-500', 'ring-1', 'ring-rose-500', 'animate-shake');
      }
      if (errorMsg) {
        errorMsg.classList.add('hidden');
      }
      updateShareUrlDisplay();
    }

    async function startBroadcast() {
      if (state.isLive) return;

      const topicInput = document.getElementById('room-title-input');
      const errorMsg = document.getElementById('topic-error-msg');
      const topicValue = topicInput ? topicInput.value.trim() : '';

      if (!topicValue) {
        if (topicInput) {
          topicInput.classList.remove('animate-shake');
          void topicInput.offsetWidth;
          topicInput.classList.add('border-rose-500', 'ring-1', 'ring-rose-500', 'animate-shake');
          topicInput.focus();
        }
        if (errorMsg) errorMsg.classList.remove('hidden');
        showToast('Veuillez saisir le sujet de la diffusion avant de démarrer.', 'warning');
        return;
      }

      clearTopicValidationError();

      state.isLive = true;
      state.startTime = Date.now();
      state.elapsedSeconds = 0;
      state.recordedChunks = [];
      state.sessionSpeakersLog.clear();

      state.participants.forEach((p) => {
        if (p.role === 'speaker' && p.joined) {
          state.sessionSpeakersLog.add(p.name);
        }
      });

      broadcastSyncEvent({
        type: 'ROOM_LIVE_STATE',
        senderId: localSessionId,
        isLive: true,
        topic: topicValue,
      });

      updateLiveUI(true);
      renderAll();

      if (state.timerInterval) clearInterval(state.timerInterval);
      state.timerInterval = setInterval(() => {
        state.elapsedSeconds++;
        const timerEl = document.getElementById('broadcast-timer');
        if (timerEl) timerEl.textContent = formatDuration(state.elapsedSeconds);
      }, 1000);

      startSpeakingSimulation();
      await initAudioCaptureSafe();
    }

    async function initAudioCaptureSafe() {
      cleanupAudioResources();

      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (AudioCtx) {
          state.audioContext = new AudioCtx();
          if (state.audioContext.state === 'suspended') {
            await state.audioContext.resume();
          }
          state.analyser = state.audioContext.createAnalyser();
          state.analyser.fftSize = 128;
        }
      } catch (ctxErr) {
        console.warn('AudioContext non disponible:', ctxErr);
      }

      let captureStream = null;
      try {
        if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
          captureStream = await navigator.mediaDevices.getUserMedia({ audio: true });
          state.hasRealMic = true;
          state.audioStream = captureStream;
          if (state.audioContext && state.analyser) {
            const source = state.audioContext.createMediaStreamSource(captureStream);
            source.connect(state.analyser);
          }
          showToast('Diffusion EN DIRECT démarrée avec votre microphone !', 'success');
        } else {
          throw new Error('getUserMedia non supporté');
        }
      } catch (micErr) {
        state.hasRealMic = false;
        captureStream = createSyntheticFallbackStream();
        showToast('Direct démarré (mode audio studio virtuel actif).', 'success');
      }

      startMediaRecorderSafe(captureStream);
      startVisualizer();
    }

    function createSyntheticFallbackStream() {
      try {
        if (!state.audioContext) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return null;
          state.audioContext = new AudioCtx();
        }

        const dest = state.audioContext.createMediaStreamDestination();
        const osc = state.audioContext.createOscillator();
        const gain = state.audioContext.createGain();

        osc.type = 'sine';
        osc.frequency.value = 220;
        gain.gain.value = 0.002;

        osc.connect(gain);
        gain.connect(dest);
        if (state.analyser) {
          gain.connect(state.analyser);
        }

        osc.start();
        state.synthOscillator = osc;
        return dest.stream;
      } catch (e) {
        console.warn('Fallback stream non disponible:', e);
        return null;
      }
    }

    function startMediaRecorderSafe(stream) {
      if (!stream || typeof MediaRecorder === 'undefined') return;
      try {
        state.recordedChunks = [];
        const options = MediaRecorder.isTypeSupported('audio/webm') ? { mimeType: 'audio/webm' } : undefined;
        state.mediaRecorder = options ? new MediaRecorder(stream, options) : new MediaRecorder(stream);

        state.mediaRecorder.ondataavailable = (event) => {
          if (event.data && event.data.size > 0) {
            state.recordedChunks.push(event.data);
          }
        };

        state.mediaRecorder.start(500);
      } catch (recErr) {
        console.warn('MediaRecorder non initialisé:', recErr);
        state.mediaRecorder = null;
      }
    }

    function cleanupAudioResources() {
      if (state.synthOscillator) {
        try {
          state.synthOscillator.stop();
        } catch (e) {}
        state.synthOscillator = null;
      }
      if (state.audioStream) {
        state.audioStream.getTracks().forEach((track) => track.stop());
        state.audioStream = null;
      }
      if (state.audioContext) {
        try {
          state.audioContext.close();
        } catch (e) {}
        state.audioContext = null;
      }
      state.analyser = null;
    }

    function endAndSaveBroadcast() {
      if (!state.isLive) return;
      state.isLive = false;

      clearInterval(state.timerInterval);
      clearInterval(state.simulationInterval);
      if (state.visualizerFrameId) cancelAnimationFrame(state.visualizerFrameId);

      state.participants.forEach((p) => {
        p.isSpeaking = false;
      });

      const finalizeArchive = (audioBlobUrl) => {
        const titleInput = document.getElementById('room-title-input');
        const title = titleInput && titleInput.value.trim() ? titleInput.value.trim() : 'Diffusion sans titre';
        const duration = Math.max(1, state.elapsedSeconds);
        const speakersList = Array.from(state.sessionSpeakersLog);
        if (speakersList.length === 0) speakersList.push(state.customUserName);

        const now = new Date();
        const dateFormatted =
          now.toLocaleDateString('fr-FR', { day: '2-digit', month: 'short', year: 'numeric' }) +
          ' à ' +
          now.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });

        const newRecord = {
          id: 'rec_' + Date.now(),
          title: title,
          date: dateFormatted,
          durationSeconds: duration,
          speakers: speakersList,
          audioUrl: audioBlobUrl,
        };

        state.history.unshift(newRecord);
        saveHistoryToStorage();

        cleanupAudioResources();
        updateLiveUI(false);
        renderAll();

        showToast("Diffusion terminée et sauvegardée dans l'historique !", 'success');
      };

      if (state.mediaRecorder && state.mediaRecorder.state !== 'inactive') {
        state.mediaRecorder.onstop = () => {
          const mimeType = state.mediaRecorder.mimeType || 'audio/webm';
          const blob = new Blob(state.recordedChunks, { type: mimeType });
          const url = blob.size > 0 ? URL.createObjectURL(blob) : null;
          finalizeArchive(url);
        };
        try {
          state.mediaRecorder.stop();
        } catch (e) {
          finalizeArchive(null);
        }
      } else {
        finalizeArchive(null);
      }
    }

    function updateLiveUI(isLive) {
      const badge = document.getElementById('live-badge');
      const dot = document.getElementById('live-dot');
      const statusText = document.getElementById('live-status-text');
      const timerBadge = document.getElementById('timer-badge');
      const recBadge = document.getElementById('rec-badge');
      const startBtn = document.getElementById('btn-start-live');
      const endBtn = document.getElementById('btn-end-live');
      const liveGlow = document.getElementById('live-glow');
      const visPlaceholder = document.getElementById('visualizer-placeholder');

      if (isLive) {
        badge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-500/15 border border-rose-500/30 text-rose-400 text-xs font-bold tracking-wider uppercase';
        dot.className = 'w-2 h-2 rounded-full bg-rose-500 animate-ping';
        statusText.textContent = 'En Direct';
        timerBadge.classList.remove('hidden');
        recBadge.classList.remove('hidden');
        startBtn.classList.add('hidden');
        endBtn.classList.remove('hidden');
        liveGlow.classList.remove('hidden');
        visPlaceholder.classList.add('hidden');
      } else {
        badge.className = 'inline-flex items-center gap-2 px-3 py-1 rounded-full bg-zinc-800/90 border border-zinc-700 text-zinc-400 text-xs font-bold tracking-wider uppercase';
        dot.className = 'w-2 h-2 rounded-full bg-zinc-500';
        statusText.textContent = 'Hors ligne';
        timerBadge.classList.add('hidden');
        recBadge.classList.add('hidden');
        startBtn.classList.remove('hidden');
        endBtn.classList.add('hidden');
        liveGlow.classList.add('hidden');
        visPlaceholder.classList.remove('hidden');
        document.getElementById('broadcast-timer').textContent = '00:00';

        const canvas = document.getElementById('audio-visualizer');
        if (canvas) {
          const ctx = canvas.getContext('2d');
          ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
      }
    }

    // =========================================================================
    // 4. VISUALISEUR DE SPECTRE AUDIO & SIMULATION D'ACTIVITÉ VOCALE
    // =========================================================================
    function startVisualizer() {
      const canvas = document.getElementById('audio-visualizer');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      setupCanvasSize();

      function draw() {
        if (!state.isLive) return;

        state.visualizerFrameId = requestAnimationFrame(draw);
        const width = canvas.width;
        const height = canvas.height;
        ctx.clearRect(0, 0, width, height);

        const gap = 3;
        const barCount = 36;
        const barWidth = Math.max(2, (width - (barCount - 1) * gap) / barCount);
        let dataArray = null;

        if (state.hasRealMic && state.analyser) {
          dataArray = new Uint8Array(state.analyser.frequencyBinCount);
          state.analyser.getByteFrequencyData(dataArray);
        }

        for (let i = 0; i < barCount; i++) {
          let value = 0.12;
          if (dataArray) {
            const rawVal = dataArray[i % dataArray.length] / 255;
            value = Math.max(0.12, rawVal);
          } else {
            const anySpeaking = state.participants.some((p) => p.role === 'speaker' && p.isSpeaking);
            if (anySpeaking) {
              const wave = Math.sin(Date.now() * 0.012 + i * 0.5) * 0.5 + 0.5;
              value = 0.18 + wave * (Math.random() * 0.65);
            } else {
              value = 0.1 + Math.sin(Date.now() * 0.004 + i) * 0.04;
            }
          }

          const barHeight = Math.max(4, value * (height - 8));
          const x = i * (barWidth + gap);
          const y = (height - barHeight) / 2;

          const gradient = ctx.createLinearGradient(0, y, 0, y + barHeight);
          gradient.addColorStop(0, '#a855f7');
          gradient.addColorStop(1, '#ec4899');

          ctx.fillStyle = gradient;
          ctx.beginPath();
          if (ctx.roundRect) {
            ctx.roundRect(x, y, barWidth, barHeight, 2);
          } else {
            ctx.rect(x, y, barWidth, barHeight);
          }
          ctx.fill();
        }
      }

      draw();
    }

    function startSpeakingSimulation() {
      if (state.simulationInterval) clearInterval(state.simulationInterval);
      state.simulationInterval = setInterval(() => {
        if (!state.isLive) return;
        const activeSpeakers = state.participants.filter((p) => p.role === 'speaker' && p.joined);
        activeSpeakers.forEach((sp) => {
          sp.isSpeaking = Math.random() > 0.35;
        });
        renderSpeakersAndListeners();
        if (window.lucide) lucide.createIcons();
      }, 900);
    }

    // =========================================================================
    // 5. GESTION DES RÔLES, ARRIVÉE DES AUDITEURS & ATTRIBUTION DU MICROPHONE
    // =========================================================================
    function updateMyDisplayName(newName) {
      const cleanName = newName.trim() || 'Vous';
      state.customUserName = cleanName;
      if (cleanName !== 'Vous') {
        state.hasEnteredRealName = true;
      }

      const me = getMyParticipant();
      if (!me) return;

      me.name = me.isHost ? `${cleanName} (Hôte)` : cleanName;
      me.initials = computeInitials(cleanName);

      const avatarEl = document.getElementById('my-avatar-initials');
      if (avatarEl) avatarEl.textContent = me.initials;

      if (state.isLive && me.role === 'speaker') {
        state.sessionSpeakersLog.add(me.name);
      }

      if (me.joined) {
        persistParticipantToRoomStorage(me);
        broadcastSyncEvent({
          type: 'PARTICIPANT_UPSERT',
          senderId: localSessionId,
          participant: serializeMyParticipant(),
        });
      }
      renderAll();
    }

    function switchUserRole(newRole, silent = false) {
      state.userRole = newRole;
      const hostBtn = document.getElementById('role-host-btn');
      const listenerBtn = document.getElementById('role-listener-btn');
      const me = getMyParticipant();

      if (newRole === 'host') {
        hostBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-medium transition-all flex items-center gap-1.5 bg-violet-600 text-white shadow cursor-pointer';
        listenerBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-medium text-zinc-400 hover:text-white transition-all flex items-center gap-1.5 cursor-pointer';
        if (me) {
          me.name = `${state.customUserName} (Hôte)`;
          me.isHost = true;
          me.role = 'speaker';
          me.isMuted = false;
          me.handRaised = false;
          me.joined = true;
          persistParticipantToRoomStorage(me);
          broadcastSyncEvent({
            type: 'PARTICIPANT_UPSERT',
            senderId: localSessionId,
            participant: serializeMyParticipant(),
          });
        }
        if (!silent) showToast('Mode Hôte activé (micro principal toujours actif).', 'info');
      } else {
        listenerBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-medium transition-all flex items-center gap-1.5 bg-violet-600 text-white shadow cursor-pointer';
        hostBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-medium text-zinc-400 hover:text-white transition-all flex items-center gap-1.5 cursor-pointer';
        if (me) {
          me.name = state.customUserName;
          me.isHost = false;
          me.role = 'listener';
          me.isMuted = true;
          me.isSpeaking = false;
          me.handRaised = false;
          me.joined = false;
          persistParticipantToRoomStorage(me);
          broadcastSyncEvent({
            type: 'PARTICIPANT_LEAVE',
            senderId: localSessionId,
            userId: localSessionId,
          });
        }
        if (!silent) showToast('Mode Auditeur : cliquez sur « Rejoindre le discours » et saisissez votre nom.', 'info');
      }
      renderAll();
    }

    function joinBroadcastAsListener() {
      const me = getMyParticipant();
      if (!me || me.isHost) return;
      openJoinNameModal();
    }

    function leaveBroadcastAsListener() {
      const me = getMyParticipant();
      if (!me || me.isHost) return;
      me.joined = false;
      me.role = 'listener';
      me.isMuted = true;
      me.isSpeaking = false;
      me.handRaised = false;

      persistParticipantToRoomStorage(me);
      broadcastSyncEvent({
        type: 'PARTICIPANT_LEAVE',
        senderId: localSessionId,
        userId: localSessionId,
      });

      renderAll();
      showToast('Vous avez quitté la diffusion.', 'info');
    }

    function toggleMyHandRaise() {
      const me = getMyParticipant();
      if (!me || me.role !== 'listener' || !me.joined) return;

      me.handRaised = !me.handRaised;
      persistParticipantToRoomStorage(me);
      broadcastSyncEvent({
        type: 'PARTICIPANT_UPSERT',
        senderId: localSessionId,
        participant: serializeMyParticipant(),
      });

      if (me.handRaised) {
        showToast("Vous avez levé la main ! L'hôte a reçu votre demande.", 'warning');
      } else {
        showToast('Vous avez baissé la main.', 'info');
      }
      renderAll();
    }

    function createSimulatedGuestListener() {
      state.guestCounter += 1;
      const num = state.guestCounter;
      const color = LISTENER_COLORS[(num - 1) % LISTENER_COLORS.length];
      const guestName = `Auditeur invité #${num}`;
      const listener = {
        id: 'sim_' + Date.now() + '_' + num,
        name: guestName,
        role: 'listener',
        isHost: false,
        isMe: false,
        isSimulated: true,
        isMuted: true,
        isSpeaking: false,
        handRaised: false,
        joined: true,
        avatarColor: color,
        initials: `I${num}`,
        lastSeen: Date.now(),
      };
      state.participants.push(listener);
      return listener;
    }

    function simulateListenerJoin() {
      const newcomer = createSimulatedGuestListener();
      renderAll();
      showToast(`${newcomer.name} a rejoint les auditeurs en ligne.`, 'info');
    }

    function simulateRandomHandRaise() {
      let availableListeners = state.participants.filter(
        (p) => p.role === 'listener' && !p.handRaised && !p.isMe && p.joined
      );

      if (availableListeners.length === 0) {
        const newcomer = createSimulatedGuestListener();
        availableListeners = [newcomer];
      }

      const randomUser = availableListeners[Math.floor(Math.random() * availableListeners.length)];
      randomUser.handRaised = true;
      renderAll();
      showToast(`${randomUser.name} demande la parole !`, 'warning');
    }

    function grantMicrophone(userId) {
      const user = state.participants.find((p) => p.id === userId);
      if (!user) return;

      user.joined = true;
      user.role = 'speaker';
      user.handRaised = false;
      user.isMuted = false;
      user.isSpeaking = state.isLive;

      if (state.isLive) {
        state.sessionSpeakersLog.add(user.name);
      }

      if (!user.isMe && !user.isSimulated) {
        broadcastSyncEvent({
          type: 'HOST_GRANT_MIC',
          senderId: localSessionId,
          targetUserId: user.id,
        });
      } else if (user.isMe) {
        persistParticipantToRoomStorage(user);
        broadcastSyncEvent({
          type: 'PARTICIPANT_UPSERT',
          senderId: localSessionId,
          participant: serializeMyParticipant(),
        });
      }

      renderAll();
      showToast(`Microphone accordé à ${user.name} !`, 'success');
    }

    function declineHandRaise(userId) {
      const user = state.participants.find((p) => p.id === userId);
      if (!user) return;
      user.handRaised = false;

      if (!user.isMe && !user.isSimulated) {
        broadcastSyncEvent({
          type: 'HOST_DECLINE_HAND',
          senderId: localSessionId,
          targetUserId: user.id,
        });
      }

      renderAll();
      showToast(`Demande de ${user.name} refusée.`, 'info');
    }

    function revokeMicrophone(userId) {
      const targetId = userId === 'me' ? localSessionId : userId;
      const user = state.participants.find((p) => p.id === targetId);
      if (!user || user.isHost) return;

      user.role = 'listener';
      user.isMuted = true;
      user.isSpeaking = false;
      user.handRaised = false;

      if (user.isMe) {
        persistParticipantToRoomStorage(user);
        broadcastSyncEvent({
          type: 'PARTICIPANT_UPSERT',
          senderId: localSessionId,
          participant: serializeMyParticipant(),
        });
      } else if (!user.isSimulated) {
        broadcastSyncEvent({
          type: 'HOST_REVOKE_MIC',
          senderId: localSessionId,
          targetUserId: user.id,
        });
      }

      renderAll();
      showToast(`Microphone retiré à ${user.name}.`, 'info');
    }

    // =========================================================================
    // 6. RENDU DE L'INTERFACE (INTERVENANTS, AUDITEURS, DEMANDES, CONTRÔLES)
    // =========================================================================
    function renderAll() {
      renderHandRaiseRequests();
      renderSpeakersAndListeners();
      renderMyBottomBar();
      renderHistoryList();
      if (window.lucide) lucide.createIcons();
    }

    function renderHandRaiseRequests() {
      const requests = state.participants.filter((p) => p.role === 'listener' && p.handRaised && p.joined);
      const panel = document.getElementById('hand-raise-panel');
      const list = document.getElementById('hand-raise-list');
      const badge = document.getElementById('requests-badge-count');

      if (requests.length === 0 || state.userRole !== 'host') {
        panel.classList.add('hidden');
        return;
      }

      panel.classList.remove('hidden');
      badge.textContent = requests.length;

      list.innerHTML = requests
        .map(
          (user) => `
          <div class="bg-zinc-900/90 border border-zinc-800 rounded-xl p-3 flex items-center justify-between gap-3">
            <div class="flex items-center gap-2.5 min-w-0">
              <div class="w-9 h-9 rounded-full bg-gradient-to-br ${user.avatarColor} flex items-center justify-center font-bold text-xs text-white shrink-0">
                ${user.initials}
              </div>
              <div class="truncate">
                <p class="text-sm font-semibold text-white truncate">${user.name}</p>
                <p class="text-[11px] text-amber-400">Souhaite prendre la parole</p>
              </div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <button
                type="button"
                onclick="grantMicrophone('${user.id}')"
                title="Donner le micro"
                class="px-2.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold flex items-center gap-1 transition-colors cursor-pointer"
              >
                <i data-lucide="mic" class="w-3.5 h-3.5"></i>
                <span>Accepter</span>
              </button>
              <button
                type="button"
                onclick="declineHandRaise('${user.id}')"
                title="Refuser"
                class="p-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-400 hover:text-white transition-colors cursor-pointer"
              >
                <i data-lucide="x" class="w-3.5 h-3.5"></i>
              </button>
            </div>
          </div>
        `
        )
        .join('');
    }

    function renderSpeakersAndListeners() {
      const speakers = state.participants.filter((p) => p.role === 'speaker' && p.joined);
      const listeners = state.participants.filter((p) => p.role === 'listener' && p.joined);

      document.getElementById('speakers-count').textContent = speakers.length;
      document.getElementById('listeners-count').textContent = listeners.length;
      document.getElementById('total-participants-count').textContent = speakers.length + listeners.length;

      // Rendu des intervenants sur scène
      const speakersGrid = document.getElementById('speakers-grid');
      speakersGrid.innerHTML = speakers
        .map((sp) => {
          const isActivelySpeaking = state.isLive && sp.isSpeaking;
          return `
            <div class="flex flex-col items-center text-center group relative bg-zinc-900/40 border border-zinc-800/60 rounded-2xl p-4 transition-all hover:border-zinc-700">
              <div class="relative mb-3">
                ${isActivelySpeaking ? '<div class="speaking-ring"></div><div class="speaking-ring-delay"></div>' : ''}
                <div class="w-16 h-16 sm:w-20 sm:h-20 rounded-full bg-gradient-to-br ${sp.avatarColor} flex items-center justify-center font-bold text-lg sm:text-xl text-white shadow-lg relative z-10">
                  ${sp.initials}
                </div>
                <div class="absolute -bottom-1 -right-1 z-20 w-7 h-7 rounded-full bg-violet-600 text-white border-2 border-[#121216] flex items-center justify-center shadow">
                  <i data-lucide="mic" class="w-3.5 h-3.5"></i>
                </div>
              </div>

              <div class="w-full">
                <p class="text-sm font-bold text-white truncate">${sp.name}</p>
                <div class="flex items-center justify-center gap-1.5 mt-1">
                  ${
                    sp.isHost
                      ? '<span class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-violet-500/20 text-violet-300 border border-violet-500/30">Hôte</span>'
                      : '<span class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/25">Intervenant</span>'
                  }
                  ${
                    isActivelySpeaking
                      ? '<div class="flex items-end gap-0.5 h-3.5 px-1"><span class="eq-bar"></span><span class="eq-bar"></span><span class="eq-bar"></span><span class="eq-bar"></span></div>'
                      : ''
                  }
                </div>
              </div>

              ${
                state.userRole === 'host' && !sp.isHost
                  ? `
                    <button
                      type="button"
                      onclick="revokeMicrophone('${sp.id}')"
                      class="mt-3 w-full py-1.5 px-2 rounded-lg bg-rose-500/10 hover:bg-rose-500/20 text-rose-400 border border-rose-500/20 text-[11px] font-medium transition-colors flex items-center justify-center gap-1 cursor-pointer"
                    >
                      <i data-lucide="mic-off" class="w-3 h-3"></i>
                      <span>Retirer micro</span>
                    </button>
                  `
                  : ''
              }
            </div>
          `;
        })
        .join('');

      // Rendu des auditeurs en ligne
      const listenersGrid = document.getElementById('listeners-grid');
      if (listeners.length === 0) {
        listenersGrid.innerHTML = `
          <div class="col-span-full text-center py-6 text-xs text-zinc-500">
            Aucun auditeur en ligne pour le moment. Ils apparaîtront ici dès qu'ils rejoindront la diffusion.
          </div>
        `;
      } else {
        listenersGrid.innerHTML = listeners
          .map(
            (l) => `
            <div class="flex flex-col items-center text-center group">
              <div class="relative mb-2">
                <div class="w-12 h-12 rounded-full bg-gradient-to-br ${l.avatarColor} flex items-center justify-center font-bold text-sm text-white opacity-90 group-hover:opacity-100 transition-opacity">
                  ${l.initials}
                </div>
                ${
                  l.handRaised
                    ? `
                      <span class="absolute -top-1 -right-1 w-6 h-6 rounded-full bg-amber-500 text-zinc-950 flex items-center justify-center shadow-md animate-bounce" title="Demande à parler">
                        <i data-lucide="hand" class="w-3.5 h-3.5"></i>
                      </span>
                    `
                    : ''
                }
              </div>
              <p class="text-xs font-medium text-zinc-300 truncate max-w-[85px]">${l.name}</p>
              ${
                state.userRole === 'host' && l.handRaised
                  ? `
                    <button
                      type="button"
                      onclick="grantMicrophone('${l.id}')"
                      class="mt-1 text-[10px] font-semibold px-2 py-0.5 rounded bg-violet-600 hover:bg-violet-500 text-white transition-colors cursor-pointer"
                    >
                      Donner micro
                    </button>
                  `
                  : ''
              }
            </div>
          `
          )
          .join('');
      }
    }

    function renderMyBottomBar() {
      const me = state.participants.find((p) => p.isMe);
      if (!me) return;

      const roleBadge = document.getElementById('my-role-badge');
      const micStatusText = document.getElementById('my-mic-status-text');
      const container = document.getElementById('my-controls-container');

      if (me.role === 'speaker') {
        roleBadge.textContent = me.isHost ? 'Hôte' : 'Intervenant';
        roleBadge.className = 'text-[10px] font-bold uppercase px-2 py-0.5 rounded bg-violet-500/20 text-violet-300 shrink-0';
        micStatusText.textContent = me.isHost ? 'Micro principal toujours actif' : 'Vous avez la parole sur scène';

        if (!me.isHost) {
          container.innerHTML = `
            <button
              type="button"
              onclick="revokeMicrophone('me')"
              class="px-3.5 py-2.5 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs font-medium transition-all cursor-pointer"
            >
              Quitter la scène
            </button>
          `;
        } else {
          container.innerHTML = `
            <span class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-500/10 border border-emerald-500/25 text-emerald-300 text-xs font-medium">
              <i data-lucide="mic" class="w-3.5 h-3.5"></i>
              <span>Micro principal actif</span>
            </span>
          `;
        }
      } else {
        roleBadge.textContent = 'Auditeur';
        roleBadge.className = 'text-[10px] font-bold uppercase px-2 py-0.5 rounded bg-zinc-800 text-zinc-300 shrink-0';

        if (!me.joined) {
          micStatusText.textContent = "Vous n'avez pas encore rejoint la diffusion";
          container.innerHTML = `
            <button
              type="button"
              onclick="joinBroadcastAsListener()"
              class="px-4 py-2.5 rounded-xl font-semibold text-sm transition-all flex items-center gap-2 cursor-pointer bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:from-violet-500 hover:to-fuchsia-500 text-white shadow-lg shadow-violet-600/20"
            >
              <i data-lucide="log-in" class="w-4 h-4"></i>
              <span>Rejoindre le discours</span>
            </button>
          `;
        } else {
          micStatusText.textContent = me.handRaised
            ? "En attente de l'accord de l'hôte..."
            : 'Connecté à la diffusion (écoute)';

          container.innerHTML = `
            <button
              type="button"
              onclick="toggleMyHandRaise()"
              class="px-4 py-2.5 rounded-xl font-semibold text-sm transition-all flex items-center gap-2 cursor-pointer ${
                me.handRaised
                  ? 'bg-amber-500 text-zinc-950 shadow-lg shadow-amber-500/20'
                  : 'bg-zinc-800 hover:bg-zinc-700 text-white border border-zinc-700'
              }"
            >
              <i data-lucide="hand" class="w-4 h-4"></i>
              <span>${me.handRaised ? 'Main levée (Annuler)' : 'Lever la main (Parler)'}</span>
            </button>
            <button
              type="button"
              onclick="leaveBroadcastAsListener()"
              class="px-3 py-2.5 rounded-xl bg-zinc-800/80 hover:bg-rose-500/20 hover:text-rose-300 text-zinc-400 text-xs font-medium transition-all cursor-pointer"
              title="Quitter la diffusion"
            >
              Quitter
            </button>
          `;
        }
      }
    }

    // =========================================================================
    // 7. HISTORIQUE DES DIFFUSIONS & LECTEUR AUDIO (REPLAY)
    // =========================================================================
    function renderHistoryList() {
      const list = document.getElementById('history-list');
      const countBadge = document.getElementById('history-count');
      countBadge.textContent = state.history.length;

      if (state.history.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 px-4">
            <div class="w-12 h-12 rounded-full bg-zinc-900 border border-zinc-800 flex items-center justify-center mx-auto mb-3 text-zinc-500">
              <i data-lucide="disc" class="w-6 h-6"></i>
            </div>
            <p class="text-sm font-medium text-zinc-300">Aucune diffusion enregistrée</p>
            <p class="text-xs text-zinc-500 mt-1">
              Démarrez un direct puis cliquez sur « Terminer &amp; Sauvegarder » pour archiver l'audio ici.
            </p>
          </div>
        `;
        return;
      }

      list.innerHTML = state.history
        .map((item) => {
          const isThisPlaying = state.currentlyPlayingId === item.id && state.isPlayingAudio;
          return `
            <div class="bg-zinc-900/80 border ${
              isThisPlaying ? 'border-violet-500/60 bg-violet-950/10' : 'border-zinc-800/90'
            } rounded-xl p-3.5 transition-all">
              <div class="flex items-start justify-between gap-2 mb-2">
                <h3 class="text-sm font-bold text-white leading-snug line-clamp-2">${item.title}</h3>
                <button
                  type="button"
                  onclick="deleteHistoryItem('${item.id}')"
                  title="Supprimer l'archive"
                  class="text-zinc-500 hover:text-rose-400 p-1 transition-colors shrink-0 cursor-pointer"
                >
                  <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                </button>
              </div>

              <div class="flex items-center gap-3 text-[11px] text-zinc-400 mb-3">
                <span class="flex items-center gap-1">
                  <i data-lucide="calendar" class="w-3 h-3"></i>
                  ${item.date}
                </span>
                <span class="flex items-center gap-1 font-mono text-violet-400">
                  <i data-lucide="clock" class="w-3 h-3"></i>
                  ${formatDuration(item.durationSeconds)}
                </span>
              </div>

              <div class="mb-3">
                <p class="text-[10px] uppercase tracking-wider text-zinc-500 font-semibold mb-1">
                  Intervenants (${item.speakers.length})
                </p>
                <div class="flex flex-wrap gap-1">
                  ${item.speakers
                    .map(
                      (sp) => `
                        <span class="text-[11px] px-2 py-0.5 rounded-md bg-zinc-800 text-zinc-300 border border-zinc-700/60">
                          ${sp}
                        </span>
                      `
                    )
                    .join('')}
                </div>
              </div>

              <div class="pt-2.5 border-t border-zinc-800/80 flex items-center gap-2.5">
                <button
                  type="button"
                  onclick="togglePlayReplay('${item.id}')"
                  class="w-8 h-8 rounded-full ${
                    isThisPlaying ? 'bg-rose-600 hover:bg-rose-500' : 'bg-violet-600 hover:bg-violet-500'
                  } text-white flex items-center justify-center shrink-0 transition-all shadow cursor-pointer"
                >
                  <i data-lucide="${isThisPlaying ? 'pause' : 'play'}" class="w-3.5 h-3.5 fill-current"></i>
                </button>

                <div class="flex-1">
                  <div class="w-full h-1.5 bg-zinc-800 rounded-full overflow-hidden">
                    <div
                      id="progress-${item.id}"
                      class="h-full bg-gradient-to-r from-violet-500 to-fuchsia-500 transition-all duration-200"
                      style="width: 0%"
                    ></div>
                  </div>
                  <div class="flex justify-between text-[10px] text-zinc-500 mt-1 font-mono">
                    <span id="time-curr-${item.id}">00:00</span>
                    <span>${formatDuration(item.durationSeconds)}</span>
                  </div>
                </div>

                ${
                  item.audioUrl
                    ? `
                      <a
                        href="${item.audioUrl}"
                        download="${slugify(item.title)}.webm"
                        title="Télécharger l'audio"
                        class="p-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 transition-colors"
                      >
                        <i data-lucide="download" class="w-3.5 h-3.5"></i>
                      </a>
                    `
                    : ''
                }
              </div>
            </div>
          `;
        })
        .join('');
    }

    let synthInterval = null;
    let synthContext = null;

    function togglePlayReplay(id) {
      const audioEl = document.getElementById('replay-audio-element');
      const item = state.history.find((h) => h.id === id);
      if (!item) return;

      if (state.currentlyPlayingId === id && state.isPlayingAudio) {
        stopAllReplayAudio();
        renderHistoryList();
        if (window.lucide) lucide.createIcons();
        return;
      }

      stopAllReplayAudio();
      state.currentlyPlayingId = id;
      state.isPlayingAudio = true;

      if (item.audioUrl) {
        audioEl.src = item.audioUrl;
        audioEl.play().catch(() => {
          playSyntheticDemoAudio(item);
        });

        audioEl.ontimeupdate = () => {
          const pct = audioEl.duration ? (audioEl.currentTime / audioEl.duration) * 100 : 0;
          const bar = document.getElementById(`progress-${id}`);
          const currText = document.getElementById(`time-curr-${id}`);
          if (bar) bar.style.width = `${Math.min(100, pct)}%`;
          if (currText) currText.textContent = formatDuration(Math.floor(audioEl.currentTime));
        };

        audioEl.onended = () => {
          stopAllReplayAudio();
          renderHistoryList();
          if (window.lucide) lucide.createIcons();
        };
      } else {
        playSyntheticDemoAudio(item);
      }

      renderHistoryList();
      if (window.lucide) lucide.createIcons();
    }

    function playSyntheticDemoAudio(item) {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        synthContext = new AudioCtx();
        let simTime = 0;
        const maxSimDuration = Math.min(item.durationSeconds, 15);

        const playPulse = () => {
          if (!synthContext || state.currentlyPlayingId !== item.id) return;
          const osc = synthContext.createOscillator();
          const gain = synthContext.createGain();
          const freqs = [261.63, 329.63, 392.0, 440.0];
          osc.frequency.value = freqs[Math.floor(Math.random() * freqs.length)];
          osc.type = 'sine';
          gain.gain.setValueAtTime(0.03, synthContext.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.0001, synthContext.currentTime + 0.4);
          osc.connect(gain);
          gain.connect(synthContext.destination);
          osc.start();
          osc.stop(synthContext.currentTime + 0.4);
        };

        playPulse();
        synthInterval = setInterval(() => {
          simTime++;
          playPulse();
          const pct = (simTime / maxSimDuration) * 100;
          const bar = document.getElementById(`progress-${item.id}`);
          const currText = document.getElementById(`time-curr-${item.id}`);
          if (bar) bar.style.width = `${Math.min(100, pct)}%`;
          if (currText) currText.textContent = formatDuration(simTime);

          if (simTime >= maxSimDuration) {
            stopAllReplayAudio();
            renderHistoryList();
            if (window.lucide) lucide.createIcons();
          }
        }, 1000);
      } catch (e) {
        console.error(e);
      }
    }

    function stopAllReplayAudio() {
      const audioEl = document.getElementById('replay-audio-element');
      if (audioEl) {
        audioEl.pause();
        audioEl.currentTime = 0;
      }
      if (synthInterval) {
        clearInterval(synthInterval);
        synthInterval = null;
      }
      if (synthContext) {
        try {
          synthContext.close();
        } catch (e) {}
        synthContext = null;
      }
      state.currentlyPlayingId = null;
      state.isPlayingAudio = false;
    }

    function deleteHistoryItem(id) {
      if (state.currentlyPlayingId === id) {
        stopAllReplayAudio();
      }
      state.history = state.history.filter((item) => item.id !== id);
      saveHistoryToStorage();
      renderHistoryList();
      if (window.lucide) lucide.createIcons();
      showToast("Diffusion supprimée de l'historique.", 'info');
    }

    // =========================================================================
    // 8. UTILITAIRES & NOTIFICATIONS TOAST
    // =========================================================================
    function formatDuration(totalSeconds) {
      const mins = Math.floor(totalSeconds / 60)
        .toString()
        .padStart(2, '0');
      const secs = (totalSeconds % 60).toString().padStart(2, '0');
      return `${mins}:${secs}`;
    }

    function slugify(text) {
      return text
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-+|-+$/g, '') || 'diffusion';
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;

      const toast = document.createElement('div');
      const styles = {
        success: 'bg-emerald-950/90 border-emerald-500/40 text-emerald-200',
        warning: 'bg-amber-950/90 border-amber-500/40 text-amber-200',
        info: 'bg-zinc-900/95 border-violet-500/40 text-zinc-200',
      };
      const icons = {
        success: 'check-circle-2',
        warning: 'hand',
        info: 'info',
      };

      toast.className = `pointer-events-auto flex items-center gap-3 px-4 py-3 rounded-xl border shadow-2xl backdrop-blur-md text-xs font-medium transition-all duration-300 transform translate-y-0 opacity-100 ${
        styles[type] || styles.info
      }`;

      toast.innerHTML = `
        <i data-lucide="${icons[type] || 'info'}" class="w-4 h-4 shrink-0"></i>
        <span class="flex-1">${message}</span>
      `;

      container.appendChild(toast);
      if (window.lucide) lucide.createIcons({ root: toast });

      setTimeout(() => {
        toast.classList.add('opacity-0', '-translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 3800);
    }
  </script>
</body>
</html>
```
