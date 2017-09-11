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

   </body>
</html>