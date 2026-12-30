[index.html](https://github.com/user-attachments/files/37017513/index.html)
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>O Manual dos 1% | E-book de disciplina, finanças e empreendedorismo</title>
<meta name="description" content="Guia prático digital para desenvolver disciplina, educação financeira e empreendedorismo. 8 capítulos e desafio de 30 dias.">
<meta property="og:title" content="O Manual dos 1%">
<meta property="og:description" content="Disciplina, inteligência, independência e um futuro de oportunidades.">
<meta property="og:type" content="product">
<meta name="theme-color" content="#080808">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bodoni+Moda:opsz,wght@6..96,500;6..96,700&family=Figtree:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--preto:#080808;--ouro:#D4AF37;--branco:#fff;--cinza:#808080;--serif:"Bodoni Moda",Didot,Georgia,serif}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:76px}
body{background:var(--preto);color:var(--branco);font:400 1.05rem/1.7 Figtree,system-ui,sans-serif}
a{color:inherit}
h1,h2,h3{font-family:var(--serif);line-height:1.12;font-weight:700}
h2{font-size:clamp(2rem,4.5vw,3.2rem);margin-bottom:1rem}
.wrap{width:min(1120px,100% - 40px);margin:auto}
section{padding:96px 0}
.sub{color:var(--cinza);max-width:62ch;margin-bottom:3rem}
:focus-visible{outline:2px solid var(--ouro);outline-offset:4px}

header{position:sticky;top:0;z-index:10;background:rgba(8,8,8,.94);border-bottom:1px solid #d4af3733}
nav{display:flex;justify-content:space-between;align-items:center;height:70px}
.logo{font:700 1.15rem var(--serif);color:var(--ouro);text-decoration:none}
#menu{display:flex;gap:28px;list-style:none;font-size:.95rem}
#menu a{text-decoration:none}#menu a:hover{color:var(--ouro)}
#toggle{display:none;background:none;border:1px solid var(--ouro);color:var(--ouro);padding:6px 14px;border-radius:99px;font:inherit}

.btn{display:inline-block;background:var(--ouro);color:var(--preto);font-weight:800;text-decoration:none;text-align:center;padding:18px 38px;border-radius:99px;box-shadow:0 8px 30px #d4af3740;transition:transform .25s,box-shadow .25s}
.btn:hover{transform:translateY(-3px);box-shadow:0 12px 44px #d4af3780}

.hero .wrap{display:grid;grid-template-columns:1.2fr .8fr;gap:64px;align-items:center}
.hero h1{font-size:clamp(3rem,8vw,6.2rem);color:var(--ouro)}
.hero h2{font-size:clamp(1.3rem,2.4vw,1.75rem);font-weight:500;margin:1.4rem 0}
.hero p{color:#c4c4c4;max-width:52ch;margin-bottom:2.2rem}

.livro{width:min(330px,80%);aspect-ratio:2/3;margin:auto;position:relative;background:var(--preto);border:1px solid var(--ouro);border-left:12px solid var(--ouro);border-radius:3px 10px 10px 3px;box-shadow:28px 34px 60px #000,0 0 90px #d4af3726;transform:perspective(1200px) rotateY(-16deg);transition:transform .6s;display:flex;flex-direction:column;justify-content:space-between;padding:34px 26px;text-align:center;container-type:inline-size}
.livro:hover{transform:perspective(1200px) rotateY(-4deg)}
.livro span{font:700 12cqw/1.2 var(--serif)}
.livro b{font:700 40cqw/1 var(--serif);color:var(--ouro)}
.livro small{color:#c4c4c4;font-size:5cqw}

.claro{background:var(--branco);color:var(--preto)}
.grade{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px}
.cap{border:1px solid #80808055;border-top:3px solid var(--ouro);padding:26px}
.cap i{font:500 2.4rem var(--serif);color:var(--ouro)}
.cap h3{font-size:1.3rem;margin:.6rem 0}
.cap p{font-size:.95rem;color:#555}

.benef{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));column-gap:56px;list-style:none}
.benef li{border-top:1px solid #d4af3755;padding:26px 0}
.benef h3{font-size:1.4rem;color:var(--ouro);margin-bottom:.4rem}

.galeria{display:grid;grid-auto-flow:column;grid-auto-columns:minmax(240px,1fr);gap:28px;overflow-x:auto;padding:20px 4px 30px}
figure figcaption{text-align:center;margin-top:14px;font-size:.9rem;color:#555}
.pag,.galeria .livro{width:100%;aspect-ratio:2/3;height:auto;transform:none}
.pag{background:var(--branco);color:var(--preto);border:1px solid #ddd;box-shadow:0 18px 40px #0003;padding:28px 22px;font-size:.85rem}
.pag h3{font-size:1.35rem;border-bottom:2px solid var(--ouro);padding-bottom:10px;margin-bottom:14px}
.linha{border-bottom:1px solid #bbb;height:30px;margin-bottom:8px}
.pag ol{padding-left:20px;line-height:2.3}

.oferta{text-align:center}
.caixa{max-width:620px;margin:auto;border:1px solid var(--ouro);outline:1px solid #d4af3755;outline-offset:8px;padding:56px 24px}
.de{color:var(--cinza);font-size:1.2rem}
.por{font:700 clamp(4.2rem,15vw,7rem)/1.1 var(--serif);color:var(--ouro)}
.seta{display:block;width:44px;margin:18px auto;animation:descer 1.5s ease-in-out infinite}
@keyframes descer{50%{transform:translateY(12px)}}
.caixa .btn{font-size:1.2rem;width:min(400px,100%)}
.kiwify{margin-top:18px;font-size:.9rem;color:var(--cinza)}

.faq{max-width:780px}
details{border-bottom:1px solid #80808055}
summary{cursor:pointer;padding:22px 0;font-weight:600;font-size:1.1rem}
summary::marker{color:var(--ouro)}
details p{padding-bottom:22px;color:#b5b5b5}

footer{border-top:1px solid #d4af3755;padding:56px 0;font-size:.95rem}
footer .grade{gap:36px}
footer details p{font-size:.88rem;padding-bottom:14px}
footer summary{padding:6px 0;font-size:.95rem;font-weight:400}

@media(max-width:800px){
section{padding:68px 0}
#toggle{display:block}
#menu{display:none;position:absolute;top:70px;left:0;right:0;flex-direction:column;background:var(--preto);padding:22px;gap:18px;border-bottom:1px solid var(--ouro)}
#menu.aberto{display:flex}
.hero .wrap{grid-template-columns:1fr;text-align:center}
.hero p{margin-inline:auto}
}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<header>
<nav class="wrap" aria-label="Principal">
<a class="logo" href="#inicio">O Manual dos 1%</a>
<button id="toggle" aria-expanded="false" aria-controls="menu">Menu</button>
<ul id="menu">
<li><a href="#livro">O livro</a></li><li><a href="#beneficios">Benefícios</a></li><li><a href="#previa">Prévia</a></li><li><a href="#oferta">Oferta</a></li><li><a href="#faq">Dúvidas</a></li>
</ul>
</nav>
</header>

<main>
<section class="hero" id="inicio">
<div class="wrap">
<div>
<h1>O MANUAL DOS 1%</h1>
<h2>Como desenvolver disciplina, inteligência, independência e construir um futuro de oportunidades.</h2>
<p>Motivação passa. Método fica. Este guia digital transforma a vontade de mudar de vida em passos práticos, para você começar hoje, com o que já tem.</p>
<a class="btn comprar" href="#oferta">QUERO MEU E-BOOK!</a>
</div>
<div class="livro" role="img" aria-label="Capa do e-book O Manual dos 1%"><span>O MANUAL<br>DOS</span><b>1%</b><small>Disciplina, inteligência e independência</small></div>
</div>
</section>

<section class="claro" id="livro">
<div class="wrap">
<h2>Um guia para praticar, não só para ler</h2>
<p class="sub">Desenvolvimento pessoal, educação financeira e empreendedorismo em oito capítulos, pensados para jovens e para quem está começando.</p>
<div class="grade" id="capitulos"></div>
</div>
</section>

<section id="beneficios">
<div class="wrap">
<h2>O que você leva com você</h2>
<p class="sub">Habilidades que se constroem um dia de cada vez.</p>
<ul class="benef">
<li><h3>Desenvolvimento pessoal</h3>Entenda seus padrões e escolha no que quer evoluir.</li>
<li><h3>Organização e disciplina</h3>Monte uma rotina possível de manter, mesmo sem vontade.</li>
<li><h3>Educação financeira</h3>Aprenda a controlar gastos, poupar e planejar.</li>
<li><h3>Conhecimento sobre tecnologia</h3>Use a inteligência artificial como apoio para estudar e criar.</li>
<li><h3>Primeiros passos no empreendedorismo</h3>Tire uma ideia do papel e teste antes de investir.</li>
<li><h3>Desafio prático de 30 dias</h3>Uma ação por dia para colocar o conteúdo em movimento.</li>
</ul>
</div>
</section>

<section class="claro" id="previa">
<div class="wrap">
<h2>Espie por dentro</h2>
<p class="sub">Capa, capítulos e exercícios. Deslize para o lado para ver tudo.</p>
<div class="galeria">
<figure><div class="livro"><span>O MANUAL<br>DOS</span><b>1%</b><small>E-book digital</small></div><figcaption>Capa</figcaption></figure>
<figure><div class="pag"><h3>Sumário</h3><ol id="sumario"></ol></div><figcaption>Os capítulos</figcaption></figure>
<figure><div class="pag"><h3>Disciplina</h3><p>Disciplina não é fazer tudo de uma vez. É repetir o que importa até virar parte do seu dia.</p><br><p>Comece pequeno: escolha uma ação de 10 minutos e um horário fixo para ela.</p></div><figcaption>Página interna</figcaption></figure>
<figure><div class="pag"><h3>Exercício</h3><p>Qual hábito você quer começar?</p><div class="linha"></div><p>Em que horário?</p><div class="linha"></div><p>O que pode atrapalhar?</p><div class="linha"></div><div class="linha"></div></div><figcaption>Exemplo de exercício</figcaption></figure>
</div>
</div>
</section>

<section class="oferta" id="oferta">
<div class="wrap"><div class="caixa">
<h2>OFERTA ESPECIAL</h2>
<p class="de">De <s>R$ 39,90</s> por</p>
<p class="por">R$ 19,90</p>
<svg class="seta" viewBox="0 0 24 32" fill="none" stroke="#D4AF37" stroke-width="2.5" aria-hidden="true"><path d="M12 2v27M3 20l9 9 9-9"/></svg>
<a class="btn comprar" href="#oferta">QUERO MEU E-BOOK!</a>
<p class="kiwify">Pagamento processado pela Kiwify</p>
</div></div>
</section>

<section id="faq">
<div class="wrap faq">
<h2>Perguntas frequentes</h2>
<details><summary>O que é O Manual dos 1%?</summary><p>Um guia prático de desenvolvimento pessoal, educação financeira e empreendedorismo, com oito capítulos e um desafio de 30 dias.</p></details>
<details><summary>O e-book é digital?</summary><p>Sim. É um arquivo PDF, que pode ser lido no celular, tablet ou computador. Não há envio físico.</p></details>
<details><summary>Como receberei o livro?</summary><p>Após a confirmação do pagamento, a Kiwify envia o acesso para o e-mail informado na compra. Confira também a caixa de spam.</p></details>
<details><summary>O que vou aprender?</summary><p>Mentalidade, disciplina, educação financeira, aprendizado, comunicação, inteligência artificial, empreendedorismo e planejamento do futuro.</p></details>
<details><summary>Como funciona o pagamento?</summary><p>Ao clicar no botão, você vai para o checkout da Kiwify e escolhe uma das formas de pagamento disponíveis. Este site não coleta dados de pagamento.</p></details>
</div>
</section>
</main>

<footer>
<div class="wrap grade">
<div><p class="logo">O Manual dos 1%</p><p>E-book digital. Os resultados dependem da dedicação e das circunstâncias de cada leitor; não há garantia de ganhos.</p></div>
<div><h3>Contato e suporte</h3><p><a id="email" href="#"></a><br>Ajuda com acesso, pagamento e reembolso.</p></div>
<div>
<details><summary>Política de privacidade</summary><p>Este site não solicita cadastro nem coleta dados de pagamento. A compra acontece na Kiwify, que trata seus dados conforme a política dela. Carregamos fontes do Google Fonts, que recebe dados técnicos como o endereço IP. Para exercer seus direitos previstos na LGPD, escreva para o e-mail de contato.</p></details>
<details><summary>Termos de uso</summary><p>O e-book é para uso pessoal; é proibido copiar, revender ou distribuir. O conteúdo é educativo e não é consultoria financeira. Em compras online, você pode desistir em até 7 dias, conforme o art. 49 do Código de Defesa do Consumidor.</p></details>
</div>
</div>
</footer>

<script>
/* ===== PERSONALIZE AQUI ===== */
const KIWIFY_CHECKOUT_URL = "https://pay.kiwify.com.br/Z4kdvoU";
const EMAIL_SUPORTE = "seuemail@exemplo.com";
/* ============================ */

const capitulos = [
 ["Mentalidade","Troque desculpas por responsabilidade e aprenda com os erros."],
 ["Disciplina","Crie hábitos e rotinas que continuam quando a motivação acaba."],
 ["Educação financeira","Organize o dinheiro, controle gastos e comece a poupar."],
 ["Inteligência e aprendizado","Estude melhor e transforme informação em habilidade."],
 ["Comunicação","Ouça, fale com clareza e apresente suas ideias."],
 ["Inteligência artificial","Use ferramentas de IA com senso crítico."],
 ["Empreendedorismo","Encontre problemas reais e teste soluções simples."],
 ["Planejamento do futuro","Defina metas e divida cada uma em próximos passos."]
];
document.getElementById("capitulos").innerHTML = capitulos.map(([t,d],i)=>`<article class="cap"><i>${i+1}</i><h3>${t}</h3><p>${d}</p></article>`).join("");
document.getElementById("sumario").innerHTML = capitulos.map(c=>`<li>${c[0]}</li>`).join("");

const linkPronto = /^https:\/\//.test(KIWIFY_CHECKOUT_URL);
document.querySelectorAll(".comprar").forEach(b=>{
  if(linkPronto){ b.href = KIWIFY_CHECKOUT_URL; return; }
  b.addEventListener("click",()=>console.warn("Configure KIWIFY_CHECKOUT_URL"));
});

const email = document.getElementById("email");
email.textContent = EMAIL_SUPORTE;
email.href = "mailto:" + EMAIL_SUPORTE;

const toggle = document.getElementById("toggle"), menu = document.getElementById("menu");
const abrir = v => { menu.classList.toggle("aberto",v); toggle.setAttribute("aria-expanded",v); };
toggle.onclick = () => abrir(!menu.classList.contains("aberto"));
menu.onclick = () => abrir(false);
</script>
</body>
</html>
