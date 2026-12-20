# Webtoon English — onde ficam imagem e áudio

Wellington, regra simples:

- **Imagem: Blogger** (sobe no post, ele guarda)
- **Áudio MP3: GitHub Pages** (link direto, o player do post toca)
- **Drive: não** — o arquivo abre, mas dentro do post fica em 0:00. Foi o problema do "The New Neighbor".

## A pasta já está pronta pra subir

```
episodios/
  the-new-neighbor/
    panel-01.jpg   audio-01.mp3
    panel-02.jpg   audio-02.mp3
    panel-03.jpg   audio-03.mp3
    panel-04.jpg   audio-04.mp3
    panel-05.jpg   audio-05.mp3
index.html   <- página de teste: 1 quadro por vez, play, Próximo toca o áudio seguinte
```

São os seus arquivos originais, sem regenerar nada. Conferi os 5 áudios:
11,3s · 7,9s · 8,0s · 13,5s · 15,1s — todos com som.

## Como vira link

No seu GitHub (`wellingtonpereiracontato-svg`), um repositório público
`webtoon-english` com Pages ligado gera links assim:

```
https://wellingtonpereiracontato-svg.github.io/webtoon-english/episodios/the-new-neighbor/audio-01.mp3
```

É esse link direto que entra no leitor dentro do post do Blogger.
Episódio novo = pasta nova em `episodios/`, mesmo padrão de nome
(`panel-01.jpg`, `audio-01.mp3`...).

## Antes de publicar (regra que a gente aprendeu)

Testar cada áudio **dentro do post, como visitante**: duração maior que
0:00 e tocando. Se falhar, mostrar erro — nunca cair calado pra voz do
aparelho.

Repositório público: quem tem o link baixa o arquivo. Pro blog aberto,
tudo bem. Episódio pago, depois, vai pra outro lugar.
