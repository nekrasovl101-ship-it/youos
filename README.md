# YouOS

Сайт живёт в двух местах:
- Cloudflare Workers: `https://youos.nekrasovl101.workers.dev` (`npm run deploy`)
- GitHub Pages: `https://nekrasovl101-ship-it.github.io/youos/` (`npm run pages`)

## GitHub Pages

После правки `index.html` выполни:

```bash
cd ~/Desktop/YouOS && npm run pages
```

Команда сохранит изменения и отправит их на GitHub. Сайт обновится через минуту-две.

# YouOS на Cloudflare Workers

YouOS — это один файл `index.html`. На Cloudflare он выкладывается так же, как «Луч» и «Волна», и будет жить по адресу вида
`https://youos.<твой-поддомен>.workers.dev`. Там «Луч» и «Волна» открываются прямо в окнах YouOS.

## Первый раз

Открой Терминал и выполни по очереди:

```bash
cd ~/Desktop/YouOS
```

```bash
npm install
```

```bash
npx wrangler login
```

`wrangler login` откроет браузер, чтобы войти в Cloudflare. Если ты уже входил, когда выкладывал «Луч», этот шаг можно пропустить.

## Выложить или обновить

```bash
npm run deploy
```

В конце команда напишет адрес сайта. После каждой правки `index.html` снова запусти `npm run deploy`.

## Проверить у себя перед выкладкой

```bash
npm run dev
```

Откроется локальный адрес, обычно `http://localhost:8787`.

## Что лежит в папке

- `index.html` — вся YouOS: правки делаются здесь.
- `wrangler.jsonc` — настройка Cloudflare: имя `youos`, сайт берётся из папки `public/`.
- `package.json` — команды `build`, `dev` и `deploy`. Команда `build` копирует `index.html` в `public/`.
- `public/` — создаётся сама при выкладке, руками её не трогай.
