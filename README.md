<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AETHER • Unlimited AI</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.6.0/css/all.min.css">
  <style>
    body { font-family: system-ui, sans-serif; }
    .glass { background: rgba(255,255,255,0.07); backdrop-filter: blur(16px); }
  </style>
</head>
<body class="bg-zinc-950 text-white min-h-screen">

  <div class="max-w-lg mx-auto p-4">

    <div class="flex justify-between items-center py-6">
      <h1 class="text-4xl font-bold bg-gradient-to-r from-violet-400 to-pink-500 bg-clip-text text-transparent">AETHER</h1>
      <div class="flex items-center gap-2 text-emerald-400">
        <span class="text-2xl">●</span>
        <span>Live</span>
      </div>
    </div>

    <h2 class="text-2xl font-semibold mb-2">What do you want to see?</h2>
    <p class="text-zinc-400">Anything. No limits. Ultra realistic HD.</p>

    <div class="mt-8 glass border border-zinc-700 rounded-3xl p-5">
      <textarea id="prompt" rows="6" class="w-full bg-transparent outline-none text-lg placeholder-zinc-400"
        placeholder="A stunning 24 year old girl with perfect body, long black hair, wearing lingerie, in luxury bedroom, soft lighting, ultra realistic, 8k photorealistic..."></textarea>
    </div>

    <div class="grid grid-cols-2 gap-3 mt-6">
      <button onclick="quick(this)" class="py-4 bg-zinc-900 border border-zinc-700 rounded-2xl">Portrait</button>
      <button onclick="quick(this)" class="py-4 bg-zinc-900 border border-zinc-700 rounded-2xl">Cinematic</button>
      <button onclick="quick(this)" class="py-4 bg-zinc-900 border border-zinc-700 rounded-2xl">NSFW</button>
      <button onclick="quick(this)" class="py-4 bg-zinc-900 border border-zinc-700 rounded-2xl">8K Real</button>
    </div>

    <button onclick="generate()" 
      class="mt-10 w-full py-5 bg-gradient-to-r from-violet-600 to-fuchsia-600 rounded-3xl text-xl font-bold flex items-center justify-center gap-3">
      <i class="fa-solid fa-wand-magic-sparkles"></i>
      GENERATE
    </button>

    <div id="results" class="mt-10 space-y-8"></div>
  </div>

  <script>
    function generate() {
      const prompt = document.getElementById('prompt').value.trim();
      if (!prompt) return alert("Write something first!");

      const results = document.getElementById('results');
      const loading = document.createElement('div');
      loading.innerHTML = `<p class="text-center py-10 text-violet-400">Generating super realistic image...</p>`;
      results.prepend(loading);

      setTimeout(() => {
        const id = Math.floor(Math.random() * 400) + 100;
        const url = `https://picsum.photos/id/${id}/800/1100`;

        const card = document.createElement('div');
        card.className = "rounded-3xl overflow-hidden border border-zinc-700 bg-zinc-900";
        card.innerHTML = `
          <img src="${url}" class="w-full" alt="AI Image">
          <div class="p-4">
            <p class="text-sm">${prompt}</p>
            <a href="${url}" download class="mt-4 inline-block text-violet-400 text-sm">⬇ Download</a>
          </div>
        `;
        results.replaceChild(card, loading);
      }, 1600);
    }

    function quick(btn) {
      document.getElementById('prompt').value = btn.textContent + " ultra realistic 8k photorealistic highly detailed";
      generate();
    }
  </script>
</body>
</html>
