# Sushi Vaz — Landing page

Landing page do Sushi Vaz, restaurante de omakase com casas em São Paulo (Jardins e Pinheiros) e no Rio de Janeiro (Leblon). O site apresenta a experiência, a galeria, o Kaitai, as casas e a equipe, e leva a reserva para o WhatsApp.

## Seções

Compostas em `src/App.tsx`:

- **Nav** com navegação
- **Hero**, **Experience** e **Gallery**
- **Kaitai**
- **Houses**: as três casas, com endereço, link de mapa e WhatsApp (dados em [`src/data/site.ts`](src/data/site.ts))
- **Booking** e **Team**
- **Footer**

## Tecnologias

- [React](https://react.dev/) 19, TypeScript e [Vite](https://vite.dev/)
- [GSAP](https://gsap.com/) e [Motion](https://motion.dev/) para animações (`reducedMotion="user"`)
- [Lenis](https://lenis.darkroom.engineering/) para rolagem suave
- [lucide-react](https://lucide.dev/) para ícones
- ESLint com `typescript-eslint`

## Como executar

Requer Node.js e npm.

```bash
npm install
npm run dev
```

| Comando | Descrição |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Checagem de tipos (`tsc -b`) e build de produção |
| `npm run lint` | ESLint |
| `npm run preview` | Pré-visualização do build |

## Estrutura

```text
.
├── index.html
├── public/            # Fotos, vídeos, logo e imagens do nigiri (WebP)
├── scripts/           # Utilitários Python de tratamento de mídia
└── src/
    ├── App.tsx
    ├── animations/    # SushiAssembly, SushiPhoto, Waves
    ├── components/    # Nav, Reveal, ícones
    ├── data/site.ts   # Contato e dados das casas
    ├── hooks/         # useLenis
    ├── lib/           # gsap, playVideo
    ├── sections/      # Seções da página
    └── styles/global.css
```

### Scripts de mídia

A pasta `scripts/` traz utilitários em Python usados para tratar mídia (remoção de fundo por chroma key):

- `key_chef.py`: remove o fundo cinza do vídeo do chef e gera WebM com transparência (usa `imageio_ffmpeg`, NumPy, Pillow e SciPy).
- `key_nigiri.py` e `key_folha.py`: recortam o fundo de imagens do nigiri e da folha decorativa e salvam em WebP/PNG (usam NumPy e Pillow).

Os dois últimos apontam para um caminho de entrada fixo do ambiente do autor (`ASSETS`) e precisam ser ajustados para uso em outra máquina. Não são necessários para executar o site.

## Licença

[MIT](LICENSE).
