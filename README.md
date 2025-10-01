# Codeola_AI_0_to_RAG

🛣️ Ligne Directrice "De 0 à ton Agent RAG"

Durée totale : une petite série de blogs (8 à 10 étapes environ).

🔹 Étape 1 — "Ton premier Python rigolo 🐍"

But : écrire ton premier script Python qui parle.

Code : print("Hello, monde... ou devrais-je dire, humain ?")

Objectif caché : installer Python, comprendre print, variables, lancer un script.

🔹 Étape 2 — "Ton ordi devient voyant 🔮"

But : un mini-bot qui prédit l’âge de ton ordi (ou une date random).

Objectif caché : fonctions, input(), conditions.

On apprend que l’IA c’est des calculs + des règles avant d’être magique.

🔹 Étape 3 — "Ton premier cerveau IA 🤖"

But : créer un mini-classificateur (ex: deviner si une phrase est "pizza" ou "salade").

Objectif caché : découvrir scikit-learn, la logique apprentissage (fit / predict).

🔹 Étape 4 — "Un perroquet intelligent 🦜"

But : utiliser un LLM en API (genre OpenAI ou LM Studio) pour répéter tes phrases.

Objectif caché : comprendre prompt → réponse, début du monde des LLM.

🔹 Étape 5 — "Le chatbot qui se prend pour Yoda 🌌"

But : modifier la réponse de l’IA pour donner un style (Yoda, pirate, ado TikTok).

Objectif caché : apprendre à post-traiter la sortie d’un LLM.

🔹 Étape 6 — "Ton IA a une mémoire 🧠"

But : stocker l’historique des discussions pour que l’IA se souvienne.

Objectif caché : introduire vecteurs, embeddings (en version simple, genre sauvegarde de texte dans une liste).

🔹 Étape 7 — "L’IA bibliothécaire 📚"

But : donner un petit corpus (articles, tes propres notes) et permettre à l’IA de retrouver l’info.

Objectif caché : introduire FAISS ou Chroma → stockage vectoriel.

C’est la première pierre du RAG.

🔹 Étape 8 — "Ton premier RAG ⚡"

But : l’IA répond à une question en allant chercher dans ta base de texte.

Objectif caché : mettre en place un pipeline simple :

Transformer le texte en vecteurs

Chercher la réponse

Envoyer au LLM

🔹 Étape 9 — "Ton Agent perso 🕹️"

But : créer un petit agent qui choisit une action :

Répondre avec le LLM

Chercher dans la base (RAG)

Ou dire "je sais pas"

Objectif caché : comprendre la boucle perception → décision → action.

🔹 Étape 10 — "Ton Agent upgrade 🚀"

But : donner des outils à l’agent (Google search mock, calculatrice, lecteur de fichiers).

Objectif caché : montrer comment on passe d’un RAG à un agent multi-outils.

🎉 Résultat final

Au bout du chemin, le lecteur sait :

coder en Python

utiliser un LLM

stocker des données vectorielles

construire un pipeline RAG

enrober tout ça dans un agent

Tout ça sans jamais lire le mot "cours" ou "travail", juste en faisant des expériences marrantes.
