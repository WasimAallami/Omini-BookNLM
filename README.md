# Omini-BookNLM<!doctype html>
<html lang="fr" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Omini BookNLM</title>
  <script src="/_sdk/data_sdk.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      box-sizing: border-box;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
 </head>
 <body class="h-full">
  <div id="app-container" class="h-full w-full overflow-auto"><!-- Écran de vérification email -->
   <div id="email-verification" class="min-h-full w-full flex items-center justify-center p-6">
    <div class="w-full max-w-md bg-white rounded-2xl shadow-2xl p-8">
     <div class="text-center mb-8">
      <h1 id="app-title" class="text-4xl font-bold mb-2">Omini BookNLM</h1>
      <p class="text-gray-600">Propulsé par Omini AI for Business</p>
     </div>
     <div class="mb-6">
      <p class="text-gray-700 mb-4 text-center">Entrez votre e-mail pour accéder au test prévisuel</p>
      <form id="email-form" class="space-y-4">
       <div><label for="email-input" class="block text-sm font-medium text-gray-700 mb-2">Adresse e-mail</label> <input type="email" id="email-input" required placeholder="votre@email.com" class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 transition-colors">
       </div><button type="submit" id="submit-btn" class="w-full py-3 rounded-lg font-semibold transition-all"> Accéder au Test Prévisuel </button>
      </form>
     </div>
     <div class="text-xs text-gray-500 text-center">
      En continuant, vous acceptez de tester une version préliminaire
     </div>
    </div>
   </div><!-- Application principale -->
   <div id="main-app" class="hidden min-h-full w-full flex flex-col"><!-- Header -->
    <header class="w-full shadow-md p-4">
     <div class="max-w-6xl mx-auto flex items-center justify-between">
      <div>
       <h1 id="main-app-title" class="text-2xl font-bold">Omini BookNLM</h1>
       <p class="text-sm opacity-75">Assistant IA intégré</p>
      </div><button id="spectator-btn" class="px-4 py-2 rounded-lg font-medium transition-all"> 👁️ Mode Spectateur </button>
     </div>
    </header><!-- Menu Navigation -->
    <nav class="w-full shadow-sm p-2">
     <div class="max-w-6xl mx-auto flex gap-2"><button id="notes-tab" class="tab-btn px-6 py-3 rounded-lg font-semibold transition-all"> 📝 Mes Notes </button> <button id="ai-chat-tab" class="tab-btn px-6 py-3 rounded-lg font-semibold transition-all opacity-60"> 💬 Discuter avec Omini AI for Business gratuitement </button>
     </div>
    </nav><!-- Section Notes -->
    <div id="notes-section" class="flex-1 w-full p-6 overflow-auto">
     <div class="max-w-6xl mx-auto">
      <div class="bg-white rounded-2xl shadow-lg p-6 mb-6">
       <h2 class="text-xl font-bold mb-4">Créer une nouvelle note</h2><!-- Palette de couleurs -->
       <div class="flex gap-2 mb-4"><span class="text-sm font-medium mr-2">Couleur:</span> <button class="color-btn w-8 h-8 rounded-full border-2 border-gray-300" data-color="#ffffff" style="background: #ffffff;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#ffeb3b" style="background: #ffeb3b;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#ff9800" style="background: #ff9800;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#e91e63" style="background: #e91e63;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#9c27b0" style="background: #9c27b0;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#2196f3" style="background: #2196f3;"></button> <button class="color-btn w-8 h-8 rounded-full border-2 border-transparent" data-color="#4caf50" style="background: #4caf50;"></button>
       </div>
       <form id="note-form"><label for="note-textarea" class="block text-sm font-medium text-gray-700 mb-2">Votre note</label> <textarea id="note-textarea" rows="4" placeholder="Écrivez votre note ici... L'IA détectera automatiquement les questions et y répondra !" class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:outline-none focus:border-blue-500 resize-none"></textarea> <!-- Aperçu réponse IA en temps réel -->
        <div id="ai-preview" class="hidden mt-3 p-3 bg-blue-50 border-l-4 border-blue-500 rounded">
         <p id="ai-preview-text" class="text-sm text-blue-800 font-semibold"></p>
        </div><button type="submit" id="save-note-btn" class="mt-4 px-6 py-2 rounded-lg font-semibold transition-all"> 💾 Enregistrer la note </button>
       </form>
      </div><!-- Liste des notes -->
      <div id="notes-container" class="space-y-4"><!-- Les notes seront ajoutées ici -->
      </div>
     </div>
    </div><!-- Section Chat IA -->
    <div id="chat-section" class="hidden flex-1 w-full p-6 overflow-auto flex flex-col">
     <div class="max-w-4xl mx-auto w-full flex-1 flex flex-col">
      <div class="bg-white rounded-2xl shadow-lg flex-1 flex flex-col" style="max-height: 70%;">
       <div class="p-4 border-b">
        <h2 class="text-xl font-bold">💬 Chat avec Omini AI for Business</h2>
        <p class="text-sm text-gray-600">Posez vos questions à l'IA</p>
       </div>
       <div id="chat-messages" class="flex-1 overflow-auto p-4 space-y-3">
        <div class="p-4 rounded-lg bg-blue-50 border border-blue-200">
         <p class="text-sm text-blue-800">🤖 <strong>Omini AI:</strong> Bonjour ! Je suis là pour vous aider. Posez-moi des questions mathématiques ou générales !</p>
        </div>
       </div>
       <div class="p-4 border-t">
        <form id="chat-form" class="flex gap-2"><label for="chat-input" class="sr-only">Message</label> <input type="text" id="chat-input" placeholder="Tapez votre message..." class="flex-1 px-4 py-2 border-2 border-gray-300 rounded-lg focus:outline-none focus:border-blue-500" required> <button type="submit" id="send-chat-btn" class="px-6 py-2 rounded-lg font-semibold transition-all"> Envoyer </button>
        </form>
        <p class="text-xs text-gray-500 mt-2 text-center">Omini AI for Business est attribué gratuitement si vous accédez à Omini BookNLM</p>
       </div>
      </div>
     </div>
    </div><!-- Footer avec avertissement -->
    <footer class="w-full shadow-inner p-4 mt-auto">
     <div class="max-w-6xl mx-auto text-center">
      <p class="font-bold text-sm">⚠️ Test Prévisuel NOTICE</p>
      <p id="preview-notice" class="text-xs mt-1"></p>
     </div>
    </footer>
   </div><!-- Modal Mode Spectateur -->
   <div id="spectator-modal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-6 z-50">
    <div class="bg-white rounded-2xl shadow-2xl p-8 max-w-4xl w-full max-h-[90%] overflow-auto">
     <div class="flex justify-between items-center mb-6">
      <h2 class="text-2xl font-bold">👁️ Mode Spectateur - Aperçu des notes</h2><button id="close-spectator" class="text-gray-500 hover:text-gray-700 text-2xl">✕</button>
     </div>
     <div id="spectator-content" class="space-y-4"><!-- Les notes en lecture seule seront affichées ici -->
     </div>
    </div>
   </div>
  </div>
  <script>
    const defaultConfig = {
      app_title: "Omini BookNLM",
      preview_notice: "Attention à ce que vous faites car le site est en avant-première.",
      background_color: "#f0f4f8",
      surface_color: "#ffffff",
      text_color: "#1a202c",
      primary_action_color: "#3b82f6",
      secondary_action_color: "#10b981",
      footer_color: "#fef3c7",
      font_family: "system-ui",
      font_size: 16
    };

    let allNotes = [];
    let selectedColor = "#ffffff";
    let isEmailVerified = false;

    // Fonction pour détecter et répondre aux questions
    function detectAndAnswerQuestion(text) {
      const lowerText = text.toLowerCase();
      
      // Détection de calculs mathématiques
      const mathRegex = /(\d+)\s*[\+\-\*\/×÷]\s*(\d+)/g;
      const mathMatch = text.match(mathRegex);
      if (mathMatch) {
        const calculation = mathMatch[0];
        try {
          const result = eval(calculation.replace('×', '*').replace('÷', '/'));
          return `🤖 Omini AI: La réponse est ${result}`;
        } catch (e) {
          return null;
        }
      }

      // Détection de questions g��nérales
      const questionWords = ['quel', 'quelle', 'quels', 'quelles', 'comment', 'pourquoi', 'qui', 'quand', 'où', 'combien', '?'];
      const hasQuestion = questionWords.some(word => lowerText.includes(word));
      
      if (hasQuestion) {
        // Réponses intelligentes basées sur le contenu
        if (lowerText.includes('capitale') && lowerText.includes('france')) {
          return "🤖 Omini AI: La capitale de la France est Paris.";
        }
        if (lowerText.includes('couleur') && lowerText.includes('ciel')) {
          return "🤖 Omini AI: Le ciel est généralement bleu en raison de la diffusion de la lumière.";
        }
        if (lowerText.includes('heure') || lowerText.includes('temps')) {
          return `🤖 Omini AI: Il est actuellement ${new Date().toLocaleTimeString('fr-FR')}.`;
        }
        // Réponse par défaut
        return "🤖 Omini AI: J'ai détecté votre question. Je suis là pour vous aider avec vos notes et calculs !";
      }
      
      return null;
    }

    // Data SDK Handler
    const dataHandler = {
      onDataChanged(data) {
        allNotes = data;
        renderNotes();
      }
    };

    // Render des notes
    function renderNotes() {
      const container = document.getElementById('notes-container');
      
      if (allNotes.length === 0) {
        container.innerHTML = `
          <div class="text-center py-12 text-gray-500">
            <p class="text-xl">📝 Aucune note pour le moment</p>
            <p class="text-sm mt-2">Créez votre première note ci-dessus !</p>
          </div>
        `;
        return;
      }

      container.innerHTML = allNotes.map(note => `
        <div class="rounded-xl shadow-md p-6 border-l-4" style="background-color: ${note.color}; border-left-color: ${getDarkerColor(note.color)};">
          <div class="flex justify-between items-start mb-3">
            <span class="text-xs opacity-75">${new Date(note.created_at).toLocaleString('fr-FR')}</span>
            <button class="delete-note-btn text-red-500 hover:text-red-700 font-bold" data-id="${note.__backendId}">🗑️</button>
          </div>
          <p class="whitespace-pre-wrap mb-3" style="color: ${note.color === '#ffffff' ? '#1a202c' : '#000000'};">${note.content}</p>
          ${note.ai_response ? `
            <div class="mt-3 pt-3 border-t-2 border-opacity-30" style="border-color: ${getDarkerColor(note.color)};">
              <p class="text-sm font-semibold" style="color: ${note.color === '#ffffff' ? '#1a202c' : '#000000'};">${note.ai_response}</p>
            </div>
          ` : ''}
        </div>
      `).join('');

      // Event listeners pour suppression
      document.querySelectorAll('.delete-note-btn').forEach(btn => {
        btn.addEventListener('click', async (e) => {
          const noteId = e.target.dataset.id;
          const note = allNotes.find(n => n.__backendId === noteId);
          if (note) {
            e.target.disabled = true;
            e.target.textContent = '⏳';
            const result = await window.dataSdk.delete(note);
            if (!result.isOk) {
              e.target.disabled = false;
              e.target.textContent = '🗑️';
              showToast('Erreur lors de la suppression');
            }
          }
        });
      });
    }

    // Fonction helper pour assombrir une couleur
    function getDarkerColor(hex) {
      const r = parseInt(hex.slice(1, 3), 16);
      const g = parseInt(hex.slice(3, 5), 16);
      const b = parseInt(hex.slice(5, 7), 16);
      return `rgb(${Math.max(0, r - 40)}, ${Math.max(0, g - 40)}, ${Math.max(0, b - 40)})`;
    }

    // Notification toast
    function showToast(message) {
      const toast = document.createElement('div');
      toast.className = 'fixed top-4 right-4 px-6 py-3 rounded-lg shadow-lg text-white font-semibold z-50';
      toast.style.backgroundColor = window.elementSdk?.config?.primary_action_color || defaultConfig.primary_action_color;
      toast.textContent = message;
      document.body.appendChild(toast);
      setTimeout(() => toast.remove(), 3000);
    }

    // Vérification email
    document.getElementById('email-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const emailInput = document.getElementById('email-input');
      const submitBtn = document.getElementById('submit-btn');
      
      if (emailInput.value && emailInput.validity.valid) {
        submitBtn.disabled = true;
        submitBtn.textContent = 'Vérification...';
        
        setTimeout(() => {
          isEmailVerified = true;
          document.getElementById('email-verification').classList.add('hidden');
          document.getElementById('main-app').classList.remove('hidden');
          showToast('✅ Accès autorisé au test prévisuel !');
        }, 1000);
      }
    });

    // Sélection de couleur
    document.querySelectorAll('.color-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.color-btn').forEach(b => {
          b.classList.remove('border-gray-800');
          b.classList.add('border-transparent');
        });
        btn.classList.remove('border-transparent');
        btn.classList.add('border-gray-800', 'border-4');
        selectedColor = btn.dataset.color;
      });
    });

    // Détection en temps réel de l'IA pendant la frappe
    document.getElementById('note-textarea').addEventListener('input', (e) => {
      const text = e.target.value;
      const aiPreview = document.getElementById('ai-preview');
      const aiPreviewText = document.getElementById('ai-preview-text');
      
      if (text.trim().length > 3) {
        const aiResponse = detectAndAnswerQuestion(text);
        if (aiResponse) {
          aiPreviewText.textContent = aiResponse;
          aiPreview.classList.remove('hidden');
        } else {
          aiPreview.classList.add('hidden');
        }
      } else {
        aiPreview.classList.add('hidden');
      }
    });

    // Initialisation après chargement
    setTimeout(() => {
      // Navigation entre onglets
      const notesTab = document.getElementById('notes-tab');
      const aiChatTab = document.getElementById('ai-chat-tab');
      const notesSection = document.getElementById('notes-section');
      const chatSection = document.getElementById('chat-section');
      
      if (notesTab && aiChatTab && notesSection && chatSection) {
        notesTab.addEventListener('click', () => {
          notesSection.classList.remove('hidden');
          chatSection.classList.add('hidden');
          notesTab.classList.remove('opacity-60');
          aiChatTab.classList.add('opacity-60');
        });

        aiChatTab.addEventListener('click', () => {
          notesSection.classList.add('hidden');
          chatSection.classList.remove('hidden');
          notesTab.classList.add('opacity-60');
          aiChatTab.classList.remove('opacity-60');
        });
      }

      // Chat IA
      const chatForm = document.getElementById('chat-form');
      if (chatForm) {
        chatForm.addEventListener('submit', (e) => {
          e.preventDefault();
          const input = document.getElementById('chat-input');
          const message = input.value.trim();
          
          if (!message) return;
          
          const chatMessages = document.getElementById('chat-messages');
          
          // Message utilisateur
          const userMsg = document.createElement('div');
          userMsg.className = 'p-4 rounded-lg bg-gray-100 border border-gray-200 ml-12';
          userMsg.innerHTML = `<p class="text-sm"><strong>Vous :</strong> ${message}</p>`;
          chatMessages.appendChild(userMsg);
          
          // Réponse IA
          setTimeout(() => {
            const aiResponse = detectAndAnswerQuestion(message) || "🤖 Omini AI: Je suis là pour vous aider ! Posez-moi des questions mathématiques ou générales.";
            const aiMsg = document.createElement('div');
            aiMsg.className = 'p-4 rounded-lg bg-blue-50 border border-blue-200 mr-12';
            aiMsg.innerHTML = `<p class="text-sm text-blue-800">${aiResponse}</p>`;
            chatMessages.appendChild(aiMsg);
            chatMessages.scrollTop = chatMessages.scrollHeight;
          }, 500);
          
          input.value = '';
          chatMessages.scrollTop = chatMessages.scrollHeight;
        });
      }
    }, 100);

    // Création de note
    document.getElementById('note-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const textarea = document.getElementById('note-textarea');
      const saveBtn = document.getElementById('save-note-btn');
      const content = textarea.value.trim();
      
      if (!content) return;

      if (allNotes.length >= 999) {
        showToast('⚠️ Limite de 999 notes atteinte');
        return;
      }

      const aiResponse = detectAndAnswerQuestion(content);
      
      saveBtn.disabled = true;
      saveBtn.textContent = '⏳ Enregistrement...';
      
      const result = await window.dataSdk.create({
        id: Date.now().toString(),
        content: content,
        ai_response: aiResponse || "",
        color: selectedColor,
        created_at: new Date().toISOString()
      });

      if (result.isOk) {
        textarea.value = '';
        document.getElementById('ai-preview').classList.add('hidden');
        selectedColor = '#ffffff';
        document.querySelectorAll('.color-btn').forEach(b => {
          b.classList.remove('border-gray-800', 'border-4');
          b.classList.add('border-transparent');
        });
        document.querySelector('.color-btn[data-color="#ffffff"]').classList.add('border-gray-800', 'border-4');
        showToast('✅ Note enregistrée !');
      } else {
        showToast('❌ Erreur lors de l\'enregistrement');
      }
      
      saveBtn.disabled = false;
      saveBtn.textContent = '💾 Enregistrer la note';
    });

    // Mode spectateur
    document.getElementById('spectator-btn').addEventListener('click', () => {
      const modal = document.getElementById('spectator-modal');
      const content = document.getElementById('spectator-content');
      
      if (allNotes.length === 0) {
        content.innerHTML = '<p class="text-center text-gray-500 py-8">Aucune note à afficher</p>';
      } else {
        content.innerHTML = allNotes.map(note => `
          <div class="rounded-xl p-6 border-2" style="background-color: ${note.color}; border-color: ${getDarkerColor(note.color)};">
            <div class="text-xs opacity-75 mb-2">${new Date(note.created_at).toLocaleString('fr-FR')}</div>
            <p class="whitespace-pre-wrap mb-2" style="color: ${note.color === '#ffffff' ? '#1a202c' : '#000000'};">${note.content}</p>
            ${note.ai_response ? `<p class="text-sm font-semibold mt-3 pt-3 border-t" style="color: ${note.color === '#ffffff' ? '#1a202c' : '#000000'}; border-color: ${getDarkerColor(note.color)};">${note.ai_response}</p>` : ''}
          </div>
        `).join('');
      }
      
      modal.classList.remove('hidden');
    });

    document.getElementById('close-spectator').addEventListener('click', () => {
      document.getElementById('spectator-modal').classList.add('hidden');
    });

    // Element SDK
    async function onConfigChange(config) {
      const baseFont = config.font_family || defaultConfig.font_family;
      const baseFontSize = config.font_size || defaultConfig.font_size;
      const fontStack = `${baseFont}, system-ui, -apple-system, sans-serif`;

      // Couleurs
      document.getElementById('app-container').style.backgroundColor = config.background_color || defaultConfig.background_color;
      
      // Textes
      document.getElementById('app-title').textContent = config.app_title || defaultConfig.app_title;
      document.getElementById('main-app-title').textContent = config.app_title || defaultConfig.app_title;
      document.getElementById('preview-notice').textContent = config.preview_notice || defaultConfig.preview_notice;

      // Footer
      const footer = document.querySelector('footer');
      footer.style.backgroundColor = config.footer_color || defaultConfig.footer_color;
      footer.style.color = config.text_color || defaultConfig.text_color;

      // Boutons
      const submitBtn = document.getElementById('submit-btn');
      submitBtn.style.backgroundColor = config.primary_action_color || defaultConfig.primary_action_color;
      submitBtn.style.color = '#ffffff';

      const saveBtn = document.getElementById('save-note-btn');
      saveBtn.style.backgroundColor = config.primary_action_color || defaultConfig.primary_action_color;
      saveBtn.style.color = '#ffffff';

      const spectatorBtn = document.getElementById('spectator-btn');
      spectatorBtn.style.backgroundColor = config.secondary_action_color || defaultConfig.secondary_action_color;
      spectatorBtn.style.color = '#ffffff';

      const sendChatBtn = document.getElementById('send-chat-btn');
      sendChatBtn.style.backgroundColor = config.primary_action_color || defaultConfig.primary_action_color;
      sendChatBtn.style.color = '#ffffff';

      // Onglets
      document.querySelectorAll('.tab-btn').forEach(btn => {
        if (!btn.classList.contains('opacity-60')) {
          btn.style.backgroundColor = config.primary_action_color || defaultConfig.primary_action_color;
          btn.style.color = '#ffffff';
        } else {
          btn.style.backgroundColor = 'transparent';
          btn.style.color = config.text_color || defaultConfig.text_color;
        }
      });

      // Header
      const header = document.querySelector('header');
      header.style.backgroundColor = config.surface_color || defaultConfig.surface_color;
      header.style.color = config.text_color || defaultConfig.text_color;

      // Menu nav
      const nav = document.querySelector('nav');
      nav.style.backgroundColor = config.surface_color || defaultConfig.surface_color;

      // Polices
      document.body.style.fontFamily = fontStack;
      document.getElementById('app-title').style.fontSize = `${baseFontSize * 2}px`;
      document.getElementById('main-app-title').style.fontSize = `${baseFontSize * 1.5}px`;
    }

    window.elementSdk.init({
      defaultConfig,
      onConfigChange,
      mapToCapabilities: (config) => ({
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              window.elementSdk.setConfig({ surface_color: value });
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          },
          {
            get: () => config.primary_action_color || defaultConfig.primary_action_color,
            set: (value) => {
              config.primary_action_color = value;
              window.elementSdk.setConfig({ primary_action_color: value });
            }
          },
          {
            get: () => config.secondary_action_color || defaultConfig.secondary_action_color,
            set: (value) => {
              config.secondary_action_color = value;
              window.elementSdk.setConfig({ secondary_action_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            window.elementSdk.setConfig({ font_family: value });
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            window.elementSdk.setConfig({ font_size: value });
          }
        }
      }),
      mapToEditPanelValues: (config) => new Map([
        ["app_title", config.app_title || defaultConfig.app_title],
        ["preview_notice", config.preview_notice || defaultConfig.preview_notice]
      ])
    });

    // Initialisation du Data SDK
    (async () => {
      const result = await window.dataSdk.init(dataHandler);
      if (!result.isOk) {
        showToast('❌ Erreur d\'initialisation');
      }
    })();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9abe2f4ba774a340',t:'MTc2NTM4NDgzNC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
