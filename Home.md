<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
      <h1>Documentação Ticket Machine</h1>
          <h2>1.  Engenharia de Requisitos</h2>
<p>As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.</p>
<h3>
<a id="user-content-11--catálogo-dos-atores" class="anchor" href="#11--cat%C3%A1logo-dos-atores" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.1  Catálogo dos Atores</h3>
<table>
<thead>
<tr>
<th>Ator</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td>Cliente</td>
<td>Usuário da máquina de vender bilhetes</td>
</tr>
</tbody>
</table>
<h3>
<a id="user-content-12--diagrama-dos-casos-de-uso" class="anchor" href="#12--diagrama-dos-casos-de-uso" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.2  Diagrama dos Casos de Uso</h3>
<p><img src="https://camo.githubusercontent.com/0973ab5b58394871157b3cfd4ead35db3b530521/68747470733a2f2f692e696d6775722e636f6d2f655752423271302e706e67" alt="Caso de Uso" data-canonical-src="https://i.imgur.com/eWRB2q0.png"></p></p>
<h3>
<a id="user-content-13--especificação-dos-casos-de-uso" class="anchor" href="#13--especifica%C3%A7%C3%A3o-dos-casos-de-uso" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.3  Especificação dos Casos de Uso</h3>
<p><strong>1.3.1  CSU01 - Inserir dinheiro</strong></p>
<table>
<thead>
<tr>
<th>Identificador</th>
<th>CSU01</th>
</tr>
</thead>
<tbody>
<tr>
<td>Nome</td>
<td>Inserir dinheiro</td>
</tr>
<tr>
<td>Atores</td>
<td>Cliente</td>
</tr>
<tr>
<td>Sumário</td>
<td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td>
</tr>
<tr>
<td>Complexidade</td>
<td>Médio</td>
</tr>
<tr>
<td>Regras de Negócio</td>
<td>N/D</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>N/D</td>
</tr>
<tr>
<td>Pós-condições</td>
<td>O valor é adicionado ao saldo total disponível</td>
</tr>
<tr>
<td>Pontos de Inclusão</td>
<td>N/D</td>
</tr>
<tr>
<td>Pontos de Extensão</td>
<td>N/D</td>
</tr>
</tbody>
</table>
<table>
  <tr>
    <td colspan="2"><b>Fluxo Principal</b></td>
  </tr>
  <tr>
    <td><b>Ações do Ator</b></td>
    <td><b>Ações do Sistema</b></td>
  </tr>
  <tr>
    <td>1. O Cliente insere uma nota de papel moeda.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td>
  </tr>
  <tr>
    <td></td>
    <td>3. O Sistema valida a nota de papel-moeda inserida.</td>
  </tr>
  <tr>
    <td></td>
    <td>4. O Sistema adiciona o valor ao saldo disponível.</td>
  </tr>
  <tr>
    <td></td>
    <td>5. O Sistema informa que a nota de papel moeda foi aceita.</td>
  </tr>
  <tr>
    <td></td>
    <td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
  </tr>
</table>
<table>
  <tr>
    <td colspan="2"><b>Fluxo de Exceção 1: 3a. O sistema não valida a nota de papel moeda</b></td>
  </tr>
  <tr>
    <td><b>Ações do Ator</b></td>
    <td><b>Ações do Sistema</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. O Sistema devolve a nota de papel moeda.</td>
  </tr>
  <tr>
    <td></td>
    <td>2. Enquanto o Cliente não retirar a nota de papel moeda, o Sistema informa que a nota de papel moeda é inválida. </td>
  </tr>
  <tr>
    <td>3. O Cliente retira a nota de papel moeda.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>4. Volta ao passo 6 do Fluxo Principal.</td>
  </tr>
</table>
<p><strong>1.3.2  CSU02 - Solicitar bilhete</strong></p>
<table>
<thead>
<tr>
<th>Identificador</th>
<th>CSU02</th>
</tr>
</thead>
<tbody>
<tr>
<td>Nome</td>
<td>Solicitar bilhete</td>
</tr>
<tr>
<td>Atores</td>
<td>Cliente</td>
</tr>
<tr>
<td>Sumário</td>
<td>Um único bilhete de transporte é impresso</td>
</tr>
<tr>
<td>Complexidade</td>
<td>Fácil</td>
</tr>
<tr>
<td>Regras de Negócio</td>
<td>N/D</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>N/D</td>
</tr>
<tr>
<td>Pós-condições</td>
<td>Um bilhete é impresso e seu valor é debitado do saldo diponível</td>
</tr>
<tr>
<td>Pontos de Inclusão</td>
<td>N/D</td>
</tr>
<tr>
<td>Pontos de Extensão</td>
<td>N/D</td>
</tr>
</tbody>
</table>
<table>
  <tr>
    <td colspan="2"><b>Fluxo Principal</b></td>
  </tr>
  <tr>
    <td><b>Ações do Ator</b></td>
    <td><b>Ações do Sistema</b></td>
  </tr>
  <tr>
    <td>1. O Cliente solicita impressão do bilhete de transporte.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema verifica o saldo e emite o bilhete.</td>
  </tr>
  <tr>
    <td></td>
    <td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
  </tr>
</table>
<table>
  <tr>
    <td colspan="2"><b>Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</b></td>
  </tr>
  <tr>
    <td><b>Ações do Ator</b></td>
    <td><b>Ações do Sistema</b></td>
  </tr>
  <tr>
    <td></td>
    <td>1. O Sistema informa que o saldo é insuficiente.</td>
  </tr>
  <tr>
    <td></td>
    <td>2. Volta ao passo 3 do Fluxo principal. </td>
  </tr>
</table>
<p><strong>1.3.3  CSU03 - Solicitar troco</strong></p>
<table>
<thead>
<tr>
<th>Identificador</th>
<th>CSU03</th>
</tr>
</thead>
<tbody>
<tr>
<td>Nome</td>
<td>Solicitar troco</td>
</tr>
<tr>
<td>Atores</td>
<td>Cliente</td>
</tr>
<tr>
<td>Sumário</td>
<td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel moeda.</td>
</tr>
<tr>
<td>Complexidade</td>
<td>Fácil</td>
</tr>
<tr>
<td>Regras de Negócio</td>
<td>N/D</td>
</tr>
<tr>
<td>Pré-condições</td>
<td>N/D</td>
</tr>
<tr>
<td>Pós-condições</td>
<td>O valor em nota de papel moeda é devolvido e o saldo disponível é zerado.</td>
</tr>
<tr>
<td>Pontos de Inclusão</td>
<td>N/D</td>
</tr>
<tr>
<td>Pontos de Extensão</td>
<td>N/D</td>
</tr>
</tbody>
</table>
<table>
  <tr>
    <td colspan="2"><b>Fluxo Principal</b></td>
  </tr>
  <tr>
    <td><b>Ações do Ator</b></td>
    <td><b>Ações do Sistema</b></td>
  </tr>
  <tr>
    <td>1. O Cliente solicita devolução do saldo restante como troco.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2.  O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel moeda.</td>
  </tr>
  <tr>
    <td></td>
    <td>3.  O sistema zera o valor do saldo.</td>
  </tr>
  <tr>
    <td></td>
    <td>3.  O sistema informa o saldo atual. Caso de uso encerrado.</td>
  </tr>
</table>
<h2>
<a id="user-content-14--protótipos" class="anchor" href="#14--prot%C3%B3tipos" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1.4  Protótipos</h2>
<p><strong>1.4.1 Tela Principal</strong></p>
<p><img src="https://camo.githubusercontent.com/59e4dc2bb24160e75ff50c61babf34f377baebc1/68747470733a2f2f696d6775722e636f6d2f514f75445a79792e706e67" alt="" data-canonical-src="https://imgur.com/QOuDZyy.png"></p>
<h2>
<a id="user-content-2--projeto-orientado-a-objetos" class="anchor" href="#2--projeto-orientado-a-objetos" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2.  Projeto Orientado a Objetos</h2>
<p><strong>2.1  Diagrama de Classes Principal</strong></p>
<p><img src="https://camo.githubusercontent.com/fe2b467ce7128cc66f011fd29bb0513e31c0d5e4/68747470733a2f2f696d6775722e636f6d2f327764654e6b592e706e67" alt="" data-canonical-src="https://imgur.com/2wdeNkY.png"></p>
<p><strong>2.2  Diagrama de Classes de interação</strong></p>
<p><img src="https://camo.githubusercontent.com/383f60a69d715e395ad8ba0ec51b54df43c639a1/68747470733a2f2f696d6775722e636f6d2f616e4a787445422e706e67" alt="" data-canonical-src="https://imgur.com/anJxtEB.png"></p>
<p><strong>2.3  Diagrama de Sequencia - Inserir dinheiro</strong></p>
<p><img src="https://camo.githubusercontent.com/9d0c2ae64da659f13f61ecc7f6085b01e4791a5e/68747470733a2f2f696d6775722e636f6d2f386e6d5a706c752e706e67" alt="" data-canonical-src="https://imgur.com/8nmZplu.png"></p>
<p><strong>2.4  Diagrama de Sequencia - Solicitar bilhete</strong></p>
<p><img src="https://camo.githubusercontent.com/caaa7927ea6c201da07fabd4791100cdca2d4868/68747470733a2f2f696d6775722e636f6d2f664476324d4e562e706e67" alt="" data-canonical-src="https://imgur.com/fDv2MNV.png"></p>
<p><strong>2.5  Diagrama de Sequencia - Solicitar troco</strong></p>
<p><img src="https://camo.githubusercontent.com/9860394b6fe2d151ae98f7c8f05188e0239d69d3/68747470733a2f2f696d6775722e636f6d2f6850304b3646732e706e67" alt="" data-canonical-src="https://imgur.com/hP0K6Fs.png"></p>
<p>É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.</p>

        </div>

    </div>
    </div>
  </div>
  </div>

  </div>
  <div class="modal-backdrop js-touch-events"></div>
</div>


    </div>
  </div>

  </div>

      
<div class="footer container-lg px-3" role="contentinfo">
  <div class="position-relative d-flex flex-justify-between py-6 mt-6 f6 text-gray border-top border-gray-light ">
    <ul class="list-style-none d-flex flex-wrap ">
      <li class="mr-3">&copy; 2017 <span title="0.16189s from unicorn-3323432443-kpc74">GitHub</span>, Inc.</li>
        <li class="mr-3"><a href="https://github.com/site/terms" data-ga-click="Footer, go to terms, text:terms">Terms</a></li>
        <li class="mr-3"><a href="https://github.com/site/privacy" data-ga-click="Footer, go to privacy, text:privacy">Privacy</a></li>
        <li class="mr-3"><a href="https://github.com/security" data-ga-click="Footer, go to security, text:security">Security</a></li>
        <li class="mr-3"><a href="https://status.github.com/" data-ga-click="Footer, go to status, text:status">Status</a></li>
        <li><a href="https://help.github.com" data-ga-click="Footer, go to help, text:help">Help</a></li>
    </ul>

    <a href="https://github.com" aria-label="Homepage" class="footer-octicon" title="GitHub">
      <svg aria-hidden="true" class="octicon octicon-mark-github" height="24" version="1.1" viewBox="0 0 16 16" width="24"><path fill-rule="evenodd" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0 0 16 8c0-4.42-3.58-8-8-8z"/></svg>
</a>
    <ul class="list-style-none d-flex flex-wrap ">
        <li class="mr-3"><a href="https://github.com/contact" data-ga-click="Footer, go to contact, text:contact">Contact GitHub</a></li>
      <li class="mr-3"><a href="https://developer.github.com" data-ga-click="Footer, go to api, text:api">API</a></li>
      <li class="mr-3"><a href="https://training.github.com" data-ga-click="Footer, go to training, text:training">Training</a></li>
      <li class="mr-3"><a href="https://shop.github.com" data-ga-click="Footer, go to shop, text:shop">Shop</a></li>
        <li class="mr-3"><a href="https://github.com/blog" data-ga-click="Footer, go to blog, text:blog">Blog</a></li>
        <li><a href="https://github.com/about" data-ga-click="Footer, go to about, text:about">About</a></li>

    </ul>
  </div>
</div>



  <div id="ajax-error-message" class="ajax-error-message flash flash-error">
    <svg aria-hidden="true" class="octicon octicon-alert" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M8.865 1.52c-.18-.31-.51-.5-.87-.5s-.69.19-.87.5L.275 13.5c-.18.31-.18.69 0 1 .19.31.52.5.87.5h13.7c.36 0 .69-.19.86-.5.17-.31.18-.69.01-1L8.865 1.52zM8.995 13h-2v-2h2v2zm0-3h-2V6h2v4z"/></svg>
    <button type="button" class="flash-close js-flash-close js-ajax-error-dismiss" aria-label="Dismiss error">
      <svg aria-hidden="true" class="octicon octicon-x" height="16" version="1.1" viewBox="0 0 12 16" width="12"><path fill-rule="evenodd" d="M7.48 8l3.75 3.75-1.48 1.48L6 9.48l-3.75 3.75-1.48-1.48L4.52 8 .77 4.25l1.48-1.48L6 6.52l3.75-3.75 1.48 1.48z"/></svg>
    </button>
    You can't perform that action at this time.
  </div>


    
    <script crossorigin="anonymous" integrity="sha256-0/jjywXESVr8eMN68y6Hf5nUfLBqgVjvr6Kuv1VnyDA=" src="https://assets-cdn.github.com/assets/frameworks-d3f8e3cb05c4495afc78c37af32e877f99d47cb06a8158efafa2aebf5567c830.js"></script>
    
    <script async="async" crossorigin="anonymous" integrity="sha256-0xFnBWG+Peg5M85zJhqXp1ZqhEs38398NGCoHGMfzus=" src="https://assets-cdn.github.com/assets/github-d311670561be3de83933ce73261a97a7566a844b37f37f7c3460a81c631fceeb.js"></script>
    
    
      <script crossorigin="anonymous" integrity="sha256-JHPhLg1b/eNJYyI4TeyftiHlYiGuPDien2Z1vcRZOa4=" src="https://assets-cdn.github.com/assets/wiki-2473e12e0d5bfde3496322384dec9fb621e56221ae3c389e9f6675bdc45939ae.js"></script>

    
  <div class="js-stale-session-flash stale-session-flash flash flash-warn flash-banner d-none">
    <svg aria-hidden="true" class="octicon octicon-alert" height="16" version="1.1" viewBox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M8.865 1.52c-.18-.31-.51-.5-.87-.5s-.69.19-.87.5L.275 13.5c-.18.31-.18.69 0 1 .19.31.52.5.87.5h13.7c.36 0 .69-.19.86-.5.17-.31.18-.69.01-1L8.865 1.52zM8.995 13h-2v-2h2v2zm0-3h-2V6h2v4z"/></svg>
    <span class="signed-in-tab-flash">You signed in with another tab or window. <a href="">Reload</a> to refresh your session.</span>
    <span class="signed-out-tab-flash">You signed out in another tab or window. <a href="">Reload</a> to refresh your session.</span>
  </div>
  <div class="facebox" id="facebox" style="display:none;">
  <div class="facebox-popup">
    <div class="facebox-content" role="dialog" aria-labelledby="facebox-header" aria-describedby="facebox-description">
    </div>
    <button type="button" class="facebox-close js-facebox-close" aria-label="Close modal">
      <svg aria-hidden="true" class="octicon octicon-x" height="16" version="1.1" viewBox="0 0 12 16" width="12"><path fill-rule="evenodd" d="M7.48 8l3.75 3.75-1.48 1.48L6 9.48l-3.75 3.75-1.48-1.48L4.52 8 .77 4.25l1.48-1.48L6 6.52l3.75-3.75 1.48 1.48z"/></svg>
    </button>
  </div>
</div>


  </body>
</html>