<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Controle de Gastos</title>
<!-- Favicon: coloque o arquivo favicon.png na mesma pasta do index.html -->
<link rel="icon" href="favicon.png">
<!-- Ícone da tela inicial do iPhone (mesmo arquivo do favicon) -->
<link rel="apple-touch-icon" href="favicon.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Gastos">
<style>
  * { box-sizing: border-box; }
  body { font-family: Arial, Helvetica, sans-serif; margin: 0; background: #f3f4f6; color: #1f2937; }
  header { background: #1e3a8a; color: #fff; padding: 12px 16px; position: sticky; top: 0; z-index: 10; transition: background .3s; }
  header h1 { margin: 0 0 8px; font-size: 20px; }
  .topo { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
  .topo small { opacity: .9; }
  nav button { background: none; border: none; color: #cbd5e1; padding: 8px 14px; cursor: pointer; font-size: 15px; border-bottom: 3px solid transparent; }
  nav button.ativa { color: #fff; border-bottom-color: #facc15; }
  main { max-width: 900px; margin: 0 auto; padding: 16px; }
  .card { background: #fff; border-radius: 10px; padding: 16px; margin-bottom: 16px; box-shadow: 0 1px 3px rgba(0,0,0,.1); }
  .card h2 { margin-top: 0; font-size: 18px; }
  .linha { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 10px; }
  label { display: flex; flex-direction: column; font-size: 13px; gap: 4px; }
  input, select { padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; font-size: 14px; }
  .btn { padding: 9px 14px; border: none; border-radius: 6px; cursor: pointer; font-size: 14px; background: #1e3a8a; color: #fff; }
  .btn:disabled { opacity: .6; cursor: wait; }
  .btn.sec { background: #e5e7eb; color: #111; }
  .btn.perigo { background: #dc2626; }
  .btn.pequeno { padding: 5px 9px; font-size: 13px; }
  .btn.link { background: none; color: #1e3a8a; padding: 4px 0; text-decoration: underline; font-size: 13px; }
  .acoes { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 12px; }
  .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }
  .metrica small { color: #6b7280; }
  .metrica strong { display: block; font-size: 20px; margin-top: 4px; }
  .entrada { color: #15803d; }
  .saida { color: #dc2626; }
  .lista { list-style: none; padding: 0; margin: 0; }
  .lista li { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 10px 0; border-bottom: 1px solid #e5e7eb; flex-wrap: wrap; }
  .info small { color: #6b7280; }
  .aviso { background: #fef3c7; padding: 10px; border-radius: 6px; font-size: 14px; margin-top: 10px; }
  .vazio { color: #6b7280; font-size: 14px; }
  .nota { color: #6b7280; font-size: 13px; margin: 8px 0 0; }
  .oculto { display: none !important; }
  .msg { position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%); background: #111827; color: #fff; padding: 10px 16px; border-radius: 6px; opacity: 0; transition: opacity .3s; pointer-events: none; z-index: 30; }
  .msg.ativa { opacity: 1; }
  .linha-percentual { display: flex; gap: 6px; align-items: flex-end; flex-wrap: wrap; margin-top: 12px; }
  .linha-percentual label { max-width: 220px; }

  /* Tela de login */
  .tela-login { min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 16px; background: #1e3a8a; }
  .caixa-login { width: 100%; max-width: 360px; margin: 0; }
  .caixa-login form { display: flex; flex-direction: column; gap: 10px; margin-top: 12px; }
  .caixa-login .btn { width: 100%; }
  .abas-login { display: flex; gap: 6px; }
  .abas-login button { flex: 1; padding: 8px; border: none; border-radius: 6px; background: #e5e7eb; cursor: pointer; font-size: 14px; }
  .abas-login button.ativa { background: #1e3a8a; color: #fff; }
  .erro { color: #dc2626; font-size: 13px; min-height: 16px; }
  .centro { text-align: center; }

  /* Tema de cor conforme o saldo do mês */
  header.tema-verde { background: #15803d; }
  header.tema-vermelho { background: #dc2626; }

  /* Alerta de saldo baixo (canto superior direito) - vale para todos os usuários */
  .alerta-saldo { position: fixed; top: 16px; right: 16px; background: #f59e0b; color: #111827; padding: 10px 14px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,.25); font-size: 14px; font-weight: bold; z-index: 40; max-width: 260px; }

  @media (max-width: 600px) {
    header h1 { font-size: 18px; }
    .alerta-saldo { top: 8px; right: 8px; left: 8px; max-width: none; }
  }
</style>
</head>
<body>

<!-- TELA DE LOGIN -->
<section id="telaLogin" class="tela-login oculto">
  <div class="card caixa-login">
    <h2>Controle de Gastos</h2>
    <div class="abas-login">
      <button type="button" id="abaEntrar" class="ativa">Entrar</button>
      <button type="button" id="abaCriar">Criar conta</button>
    </div>
    <form id="formLogin">
      <label>E-mail
        <input id="loginEmail" type="email" autocomplete="username" required>
      </label>
      <label>Senha
        <input id="loginSenha" type="password" autocomplete="current-password" required>
      </label>
      <label id="campoConfirma" class="oculto">Confirmar senha
        <input id="loginConfirma" type="password" autocomplete="new-password">
      </label>
      <div class="erro" id="erroLogin"></div>
      <button class="btn" type="submit" id="btnLogin">Entrar</button>
    </form>
    <div class="centro">
      <button class="btn link" type="button" id="btnEsqueci">Esqueci minha senha</button>
    </div>
    <p class="nota">Cada usuário vê apenas os próprios lançamentos, em qualquer aparelho.</p>
  </div>
</section>

<!-- APLICAÇÃO (visível após o login) -->
<div id="app" class="oculto">
  <header id="cabecalho">
    <div class="topo">
      <h1>Controle de Gastos</h1>
      <div>
        <small id="nomeUsuario"></small>
        <button class="btn sec pequeno" type="button" id="btnSair">Sair</button>
      </div>
    </div>
    <nav>
      <button class="ativa" data-aba="abaMes">Por mês</button>
      <button data-aba="abaConta">Por conta</button>
    </nav>
  </header>

  <div class="alerta-saldo oculto" id="alertaSaldo">Atenção: saldo do mês abaixo de R$ 100,00.</div>

  <main>
    <!-- FORMULÁRIO DE LANÇAMENTO -->
    <section class="card">
      <h2 id="tituloForm">Novo lançamento</h2>
      <form id="form">
        <div class="linha">
          <label>Tipo
            <select id="tipo">
              <option value="entrada">Entrada</option>
              <option value="saida">Saída</option>
            </select>
          </label>
          <label>Descrição
            <input id="descricao" type="text" required>
          </label>
          <label>Valor (R$)
            <input id="valor" type="number" step="0.01" min="0.01" required>
          </label>
          <label>Data
            <input id="data" type="date" required>
          </label>
          <label>Conta
            <select id="conta">
              <option value="">Selecione (opcional)</option>
              <option value="Itaú">Itaú</option>
              <option value="Sicoob">Sicoob</option>
              <option value="Sicredi">Sicredi</option>
              <option value="Banco do Brasil">Banco do Brasil</option>
            </select>
          </label>
          <label>Categoria (opcional)
            <input id="categoria" type="text">
          </label>
        </div>
        <div class="acoes">
          <button class="btn" type="submit" id="btnSalvar">Adicionar</button>
          <button class="btn sec oculto" type="button" id="btnCancelar">Cancelar edição</button>
        </div>
      </form>
    </section>

    <!-- ABA: POR MÊS -->
    <section id="abaMes">
      <div class="card">
        <label style="max-width:220px">Mês de referência
          <input type="month" id="mesSelecionado">
        </label>
      </div>

      <div class="cards">
        <div class="card metrica"><small>Entradas</small><strong class="entrada" id="totalEntradas"></strong></div>
        <div class="card metrica"><small>Saídas</small><strong class="saida" id="totalSaidas"></strong></div>
        <div class="card metrica"><small>Saldo</small><strong id="saldo"></strong></div>
      </div>

      <div class="card">
        <h2>Divisão do saldo</h2>
        <p>Para investir (<span id="rotuloPercentual">45</span>%): <strong id="paraInvestir"></strong></p>
        <p>Disponível (<span id="rotuloDisponivel">55</span>%): <strong id="disponivel"></strong></p>
        <div id="avisoSaldo" class="aviso oculto">Não há saldo positivo neste mês, portanto não há valor para investir.</div>
        <div class="linha-percentual">
          <label>Percentual para investir (%)
            <input type="number" id="percentual" step="0.01" min="0" max="100">
          </label>
          <button class="btn pequeno" type="button" id="btnSalvarPercentual">Salvar percentual</button>
        </div>
      </div>

      <div class="card">
        <h2>Lançamentos do mês</h2>
        <ul class="lista" id="listaMes"></ul>
        <p class="vazio oculto" id="vazioMes">Nenhum lançamento neste mês.</p>
      </div>
    </section>

    <!-- ABA: POR CONTA -->
    <section id="abaConta" class="oculto">
      <div class="card metrica">
        <small>Saldo total (todas as contas)</small>
        <strong id="totalGeral"></strong>
      </div>
      <div class="cards" id="cardsContas"></div>
    </section>

    <!-- BACKUP -->
    <section class="card">
      <h2>Backup</h2>
      <div class="acoes">
        <button class="btn" id="btnExportar" type="button">Exportar backup</button>
        <button class="btn sec" id="btnImportar" type="button">Importar backup</button>
        <input type="file" id="arquivoImport" accept=".json,application/json" class="oculto">
      </div>
      <p class="vazio">Seus dados ficam salvos na nuvem. O backup é uma cópia extra de segurança.</p>
    </section>
  </main>
</div>

<div class="msg" id="msg"></div>

<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-app.js";
  import {
    getAuth, onAuthStateChanged, createUserWithEmailAndPassword,
    signInWithEmailAndPassword, signOut, sendPasswordResetEmail
  } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-auth.js";
  import {
    getFirestore, doc, getDoc, setDoc, deleteDoc, collection, getDocs
  } from "https://www.gstatic.com/firebasejs/13.5.1/firebase-firestore.js";

  // ===== Firebase =====
  const firebaseConfig = {
    apiKey: "AIzaSyB-2HQhDxYaY6rFPfaWrl_KFN-pSF4MUuY",
    authDomain: "controle-de-gastos-59597.firebaseapp.com",
    projectId: "controle-de-gastos-59597",
    storageBucket: "controle-de-gastos-59597.firebasestorage.app",
    messagingSenderId: "252740349398",
    appId: "1:252740349398:web:ff831ac38815e5ea694877"
  };

  const app = initializeApp(firebaseConfig);
  const auth = getAuth(app);
  const db = getFirestore(app);

  // ===== Configuração e estado =====
  const PERCENTUAL_PADRAO = 45;
  const SALDO_MINIMO_ALERTA = 100; // alerta global, válido para todos os usuários
  const CONTAS_FIXAS = ['Itaú', 'Sicoob', 'Sicredi', 'Banco do Brasil'];

  let usuarioAtual = null;           // objeto do usuário logado (Firebase Auth)
  let lancamentos = [];
  let percentualInvestimento = PERCENTUAL_PADRAO;
  let idEmEdicao = null;
  let temaAtual = 'azul';            // 'verde', 'vermelho' ou 'azul'
  let modoLogin = 'entrar';

  // ===== Utilitários =====
  const formatarMoeda = valor => valor.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });

  function dataHojeISO() {
    const d = new Date();
    return new Date(d.getTime() - d.getTimezoneOffset() * 60000).toISOString().slice(0, 10);
  }

  function gerarId() {
    return Date.now().toString(36) + Math.random().toString(36).slice(2, 7);
  }

  function escapar(texto) {
    const div = document.createElement('div');
    div.textContent = texto;
    return div.innerHTML;
  }

  function normalizarNome(texto) {
    return String(texto || '').normalize('NFD').replace(/[\u0300-\u036f]/g, '').trim().toLowerCase();
  }

  // Converte qualquer grafia (ex.: "Itau", "itaú ") para o nome oficial da lista fixa
  function contaCanonica(nome) {
    const texto = String(nome || '').trim();
    if (!texto || texto === 'Sem conta') return 'Sem conta';
    const achada = CONTAS_FIXAS.find(c => normalizarNome(c) === normalizarNome(texto));
    return achada || texto;
  }

  function mostrarMensagem(texto) {
    const el = document.getElementById('msg');
    el.textContent = texto;
    el.classList.add('ativa');
    clearTimeout(mostrarMensagem.timer);
    mostrarMensagem.timer = setTimeout(() => el.classList.remove('ativa'), 2200);
  }

  function calcularMes(mes) {
    const doMes = lancamentos.filter(l => l.data.slice(0, 7) === mes);
    const entradas = doMes.filter(l => l.tipo === 'entrada').reduce((s, l) => s + l.valor, 0);
    const saidas = doMes.filter(l => l.tipo === 'saida').reduce((s, l) => s + l.valor, 0);
    return { doMes, entradas, saidas, saldo: entradas - saidas };
  }

  function traduzirErro(erro) {
    const mapa = {
      'auth/invalid-email': 'E-mail inválido.',
      'auth/missing-password': 'Informe a senha.',
      'auth/invalid-credential': 'E-mail ou senha incorretos.',
      'auth/user-not-found': 'E-mail ou senha incorretos.',
      'auth/wrong-password': 'E-mail ou senha incorretos.',
      'auth/email-already-in-use': 'Este e-mail já possui uma conta.',
      'auth/weak-password': 'A senha deve ter pelo menos 6 caracteres.',
      'auth/too-many-requests': 'Muitas tentativas. Aguarde alguns minutos.',
      'auth/network-request-failed': 'Sem conexão com a internet.'
    };
    return mapa[erro.code] || 'Não foi possível concluir. Tente novamente.';
  }

  // ===== Login =====
  function trocarModoLogin(modo) {
    modoLogin = modo;
    document.getElementById('abaEntrar').classList.toggle('ativa', modo === 'entrar');
    document.getElementById('abaCriar').classList.toggle('ativa', modo === 'criar');
    document.getElementById('campoConfirma').classList.toggle('oculto', modo !== 'criar');
    document.getElementById('btnLogin').textContent = modo === 'criar' ? 'Criar conta' : 'Entrar';
    document.getElementById('loginSenha').autocomplete = modo === 'criar' ? 'new-password' : 'current-password';
    document.getElementById('erroLogin').textContent = '';
  }

  async function enviarLogin(evento) {
    evento.preventDefault();
    const erro = document.getElementById('erroLogin');
    const botao = document.getElementById('btnLogin');
    erro.textContent = '';

    const email = document.getElementById('loginEmail').value.trim();
    const senha = document.getElementById('loginSenha').value;

    if (modoLogin === 'criar' && senha !== document.getElementById('loginConfirma').value) {
      erro.textContent = 'As senhas não conferem.';
      return;
    }

    botao.disabled = true;
    try {
      if (modoLogin === 'criar') {
        const cred = await createUserWithEmailAndPassword(auth, email, senha);
        await setDoc(doc(db, 'usuarios', cred.user.uid), { email, percentual: PERCENTUAL_PADRAO }, { merge: true });
      } else {
        await signInWithEmailAndPassword(auth, email, senha);
      }
      document.getElementById('formLogin').reset();
    } catch (err) {
      erro.textContent = traduzirErro(err);
    } finally {
      botao.disabled = false;
    }
  }

  async function recuperarSenha() {
    const erro = document.getElementById('erroLogin');
    const email = document.getElementById('loginEmail').value.trim();
    if (!email) {
      erro.textContent = 'Digite seu e-mail no campo acima.';
      return;
    }
    try {
      await sendPasswordResetEmail(auth, email);
      erro.textContent = '';
      mostrarMensagem('E-mail de redefinição enviado.');
    } catch (err) {
      erro.textContent = traduzirErro(err);
    }
  }

  document.getElementById('formLogin').addEventListener('submit', enviarLogin);
  document.getElementById('abaEntrar').addEventListener('click', () => trocarModoLogin('entrar'));
  document.getElementById('abaCriar').addEventListener('click', () => trocarModoLogin('criar'));
  document.getElementById('btnEsqueci').addEventListener('click', recuperarSenha);
  document.getElementById('btnSair').addEventListener('click', () => signOut(auth));

  // ===== Carregamento e sessão =====
  async function carregarConta(uid, email) {
    try {
      const perfilRef = doc(db, 'usuarios', uid);
      const perfil = await getDoc(perfilRef);
      const dadosPerfil = perfil.exists() ? perfil.data() : {};

      percentualInvestimento = typeof dadosPerfil.percentual === 'number'
        ? dadosPerfil.percentual
        : PERCENTUAL_PADRAO;

      if (!perfil.exists()) {
        await setDoc(perfilRef, { email, percentual: PERCENTUAL_PADRAO }, { merge: true });
      }

      const snap = await getDocs(collection(db, 'usuarios', uid, 'lancamentos'));
      lancamentos = snap.docs.map(d => {
        const dados = d.data();
        return { ...dados, id: d.id, conta: contaCanonica(dados.conta) };
      });
    } catch (erro) {
      console.error('Erro ao carregar dados:', erro);
      alert('Não foi possível carregar seus dados. Verifique a conexão com a internet.');
      lancamentos = [];
    }
  }

  function mostrarApp(user) {
    document.getElementById('nomeUsuario').textContent = 'Usuário: ' + user.email;
    document.getElementById('telaLogin').classList.add('oculto');
    document.getElementById('app').classList.remove('oculto');
    limparFormulario();
    renderizarTudo();
    window.scrollTo(0, 0);
  }

  function mostrarLogin() {
    usuarioAtual = null;
    lancamentos = [];
    idEmEdicao = null;
    document.getElementById('cabecalho').classList.remove('tema-verde', 'tema-vermelho');
    document.getElementById('alertaSaldo').classList.add('oculto');
    document.getElementById('app').classList.add('oculto');
    document.getElementById('telaLogin').classList.remove('oculto');
    trocarModoLogin('entrar');
  }

  onAuthStateChanged(auth, async user => {
    if (!user) {
      mostrarLogin();
      return;
    }
    usuarioAtual = user;
    await carregarConta(user.uid, user.email);
    mostrarApp(user);
  });

  // ===== Formulário de lançamento =====
  const form = document.getElementById('form');

  function limparFormulario() {
    form.reset();
    document.getElementById('data').value = dataHojeISO();
    document.getElementById('tipo').value = 'entrada';
    idEmEdicao = null;
    document.getElementById('tituloForm').textContent = 'Novo lançamento';
    document.getElementById('btnSalvar').textContent = 'Adicionar';
    document.getElementById('btnCancelar').classList.add('oculto');
  }

  function garantirOpcaoConta(nome) {
    const select = document.getElementById('conta');
    const canonica = contaCanonica(nome);
    if (!canonica || canonica === 'Sem conta') { select.value = ''; return; }
    const existente = Array.from(select.options).find(o => normalizarNome(o.value) === normalizarNome(canonica));
    if (existente) { select.value = existente.value; return; }
    const opcao = document.createElement('option');
    opcao.value = canonica;
    opcao.textContent = canonica;
    select.appendChild(opcao);
    select.value = canonica;
  }

  form.addEventListener('submit', async evento => {
    evento.preventDefault();

    const descricao = document.getElementById('descricao').value.trim();
    const valor = parseFloat(document.getElementById('valor').value);
    const data = document.getElementById('data').value;

    if (!descricao || !data || isNaN(valor) || valor <= 0) {
      alert('Preencha descrição, data e um valor maior que zero.');
      return;
    }

    const lancamento = {
      id: idEmEdicao || gerarId(),
      tipo: document.getElementById('tipo').value,
      descricao,
      valor: Math.round(valor * 100) / 100,
      data,
      conta: contaCanonica(document.getElementById('conta').value) || 'Sem conta',
      categoria: document.getElementById('categoria').value.trim()
    };

    try {
      await setDoc(doc(db, 'usuarios', usuarioAtual.uid, 'lancamentos', lancamento.id), lancamento);
    } catch (erro) {
      console.error(erro);
      alert('Não foi possível salvar. Verifique a conexão com a internet.');
      return;
    }

    if (idEmEdicao) {
      lancamentos = lancamentos.map(l => (l.id === idEmEdicao ? lancamento : l));
      mostrarMensagem('Lançamento atualizado');
    } else {
      lancamentos.push(lancamento);
      mostrarMensagem('Lançamento salvo');
    }

    limparFormulario();
    renderizarTudo();
  });

  document.getElementById('btnCancelar').addEventListener('click', limparFormulario);

  function editarLancamento(id) {
    const l = lancamentos.find(item => item.id === id);
    if (!l) return;
    document.getElementById('tipo').value = l.tipo;
    document.getElementById('descricao').value = l.descricao;
    document.getElementById('valor').value = l.valor;
    document.getElementById('data').value = l.data;
    garantirOpcaoConta(l.conta === 'Sem conta' ? '' : l.conta);
    document.getElementById('categoria').value = l.categoria || '';
    idEmEdicao = id;
    document.getElementById('tituloForm').textContent = 'Editar lançamento';
    document.getElementById('btnSalvar').textContent = 'Salvar alterações';
    document.getElementById('btnCancelar').classList.remove('oculto');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  async function excluirLancamento(id) {
    if (!confirm('Excluir este lançamento?')) return;
    try {
      await deleteDoc(doc(db, 'usuarios', usuarioAtual.uid, 'lancamentos', id));
    } catch (erro) {
      console.error(erro);
      alert('Não foi possível excluir. Verifique a conexão com a internet.');
      return;
    }
    lancamentos = lancamentos.filter(l => l.id !== id);
    if (idEmEdicao === id) limparFormulario();
    renderizarTudo();
    mostrarMensagem('Lançamento excluído');
  }

  // Funções usadas nos botões gerados dinamicamente (módulos não expõem funções globais)
  window.editarLancamento = editarLancamento;
  window.excluirLancamento = excluirLancamento;

  // ===== Abas =====
  document.querySelectorAll('nav button').forEach(botao => {
    botao.addEventListener('click', () => {
      document.querySelectorAll('nav button').forEach(b => b.classList.remove('ativa'));
      botao.classList.add('ativa');
      document.getElementById('abaMes').classList.toggle('oculto', botao.dataset.aba !== 'abaMes');
      document.getElementById('abaConta').classList.toggle('oculto', botao.dataset.aba !== 'abaConta');
    });
  });

  // ===== Tema de cor e alerta =====
  function aplicarTema(saldo, temLancamentos) {
    const cabecalho = document.getElementById('cabecalho');
    cabecalho.classList.remove('tema-verde', 'tema-vermelho');
    if (!temLancamentos) {
      temaAtual = 'azul';
    } else if (saldo > 0) {
      temaAtual = 'verde';
      cabecalho.classList.add('tema-verde');
    } else {
      temaAtual = 'vermelho';
      cabecalho.classList.add('tema-vermelho');
    }
  }

  function atualizarAlerta(saldo, temLancamentos) {
    const alerta = document.getElementById('alertaSaldo');
    alerta.classList.toggle('oculto', !(temLancamentos && saldo < SALDO_MINIMO_ALERTA));
  }

  // ===== Percentual de investimento (por usuário, salvo na nuvem) =====
  async function salvarPercentual() {
    const valor = parseFloat(document.getElementById('percentual').value);
    if (isNaN(valor) || valor < 0 || valor > 100) {
      alert('Informe um percentual entre 0 e 100.');
      return;
    }
    const novo = Math.round(valor * 100) / 100;
    try {
      await setDoc(doc(db, 'usuarios', usuarioAtual.uid), { percentual: novo }, { merge: true });
    } catch (erro) {
      console.error(erro);
      alert('Não foi possível salvar o percentual. Verifique a conexão.');
      return;
    }
    percentualInvestimento = novo;
    renderizarMes();
    mostrarMensagem('Percentual atualizado');
  }

  document.getElementById('btnSalvarPercentual').addEventListener('click', salvarPercentual);

  // ===== Aba: Por mês =====
  const seletorMes = document.getElementById('mesSelecionado');
  seletorMes.value = dataHojeISO().slice(0, 7);
  seletorMes.addEventListener('change', renderizarMes);

  function renderizarMes() {
    const mes = seletorMes.value || dataHojeISO().slice(0, 7);
    const { doMes, entradas, saidas, saldo } = calcularMes(mes);
    const ordenados = doMes.slice().sort((a, b) => a.data.localeCompare(b.data));
    const temLancamentos = doMes.length > 0;

    document.getElementById('totalEntradas').textContent = formatarMoeda(entradas);
    document.getElementById('totalSaidas').textContent = formatarMoeda(saidas);

    const elSaldo = document.getElementById('saldo');
    elSaldo.textContent = formatarMoeda(saldo);
    elSaldo.className = saldo >= 0 ? 'entrada' : 'saida';

    const paraInvestir = saldo > 0 ? saldo * percentualInvestimento / 100 : 0;
    const disponivel = saldo > 0 ? saldo - paraInvestir : saldo;

    document.getElementById('rotuloPercentual').textContent = percentualInvestimento;
    document.getElementById('rotuloDisponivel').textContent = Math.round((100 - percentualInvestimento) * 100) / 100;
    document.getElementById('percentual').value = percentualInvestimento;
    document.getElementById('paraInvestir').textContent = formatarMoeda(paraInvestir);
    document.getElementById('disponivel').textContent = formatarMoeda(disponivel);
    document.getElementById('avisoSaldo').classList.toggle('oculto', saldo > 0);

    aplicarTema(saldo, temLancamentos);
    atualizarAlerta(saldo, temLancamentos);

    const lista = document.getElementById('listaMes');
    lista.innerHTML = ordenados.map(l => {
      const [ano, m, dia] = l.data.split('-');
      return `
        <li>
          <div class="info">
            <strong>${escapar(l.descricao)}</strong><br>
            <small>${dia}/${m}/${ano} · ${escapar(l.conta)}${l.categoria ? ' · ' + escapar(l.categoria) : ''}</small>
          </div>
          <div>
            <strong class="${l.tipo === 'entrada' ? 'entrada' : 'saida'}">
              ${l.tipo === 'entrada' ? '+' : '−'} ${formatarMoeda(l.valor)}
            </strong>
            <button class="btn sec pequeno" onclick="editarLancamento('${escapar(l.id)}')">Editar</button>
            <button class="btn perigo pequeno" onclick="excluirLancamento('${escapar(l.id)}')">Excluir</button>
          </div>
        </li>`;
    }).join('');

    document.getElementById('vazioMes').classList.toggle('oculto', temLancamentos);
  }

  // ===== Aba: Por conta =====
  function renderizarContas() {
    const contas = {};
    lancamentos.forEach(l => {
      const nome = contaCanonica(l.conta);
      if (!contas[nome]) contas[nome] = { entradas: 0, saidas: 0 };
      if (l.tipo === 'entrada') contas[nome].entradas += l.valor;
      else contas[nome].saidas += l.valor;
    });

    const nomes = [...new Set([...CONTAS_FIXAS, ...Object.keys(contas)])]
      .sort((a, b) => a.localeCompare(b, 'pt-BR'));

    let totalGeral = 0;
    document.getElementById('cardsContas').innerHTML = nomes.map(nome => {
      const { entradas = 0, saidas = 0 } = contas[nome] || {};
      const saldoConta = entradas - saidas;
      totalGeral += saldoConta;

      return `
        <div class="card">
          <h2>${escapar(nome)}</h2>
          <p class="entrada">Entradas: ${formatarMoeda(entradas)}</p>
          <p class="saida">Saídas: ${formatarMoeda(saidas)}</p>
          <p><strong class="${saldoConta >= 0 ? 'entrada' : 'saida'}">Saldo: ${formatarMoeda(saldoConta)}</strong></p>
        </div>`;
    }).join('');

    const elTotal = document.getElementById('totalGeral');
    elTotal.textContent = formatarMoeda(totalGeral);
    elTotal.className = totalGeral >= 0 ? 'entrada' : 'saida';
  }

  // ===== Backup =====
  // Formato: { "tema": "...", "percentual": 45, "lancamentos": [...] }
  document.getElementById('btnExportar').addEventListener('click', () => {
    const conteudo = { tema: temaAtual, percentual: percentualInvestimento, lancamentos };
    const blob = new Blob([JSON.stringify(conteudo, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `backup-gastos-${dataHojeISO()}.json`;
    a.click();
    URL.revokeObjectURL(url);
    mostrarMensagem('Backup exportado');
  });

  const arquivoImport = document.getElementById('arquivoImport');
  document.getElementById('btnImportar').addEventListener('click', () => arquivoImport.click());

  arquivoImport.addEventListener('change', () => {
    const arquivo = arquivoImport.files[0];
    if (!arquivo) return;

    const leitor = new FileReader();
    leitor.onload = async () => {
      try {
        const bruto = JSON.parse(leitor.result);
        const dados = Array.isArray(bruto) ? bruto : (bruto && Array.isArray(bruto.lancamentos) ? bruto.lancamentos : null);
        if (!dados) throw new Error('O arquivo não contém lançamentos.');

        const validos = dados.filter(l =>
          l && typeof l.id === 'string' && l.id.length > 0 && !l.id.includes('/') &&
          (l.tipo === 'entrada' || l.tipo === 'saida') &&
          typeof l.valor === 'number' && l.valor > 0 &&
          /^\d{4}-\d{2}-\d{2}$/.test(l.data || '')
        );

        // Mescla sem duplicar IDs já existentes
        const idsExistentes = new Set(lancamentos.map(l => l.id));
        const novos = validos
          .filter(l => !idsExistentes.has(l.id))
          .map(l => ({
            id: l.id,
            tipo: l.tipo,
            descricao: String(l.descricao || ''),
            valor: l.valor,
            data: l.data,
            conta: contaCanonica(l.conta),
            categoria: String(l.categoria || '')
          }));

        await Promise.all(novos.map(l =>
          setDoc(doc(db, 'usuarios', usuarioAtual.uid, 'lancamentos', l.id), l)
        ));
        lancamentos = lancamentos.concat(novos);

        if (bruto && typeof bruto.percentual === 'number' && bruto.percentual >= 0 && bruto.percentual <= 100) {
          await setDoc(doc(db, 'usuarios', usuarioAtual.uid), { percentual: bruto.percentual }, { merge: true });
          percentualInvestimento = bruto.percentual;
        }

        renderizarTudo();
        alert(`Importação concluída: ${novos.length} lançamento(s) adicionado(s). ${validos.length - novos.length} já existiam e foram ignorados.`);
      } catch (erro) {
        console.error(erro);
        alert('Arquivo inválido ou sem conexão. Selecione um backup exportado por este sistema.');
      } finally {
        arquivoImport.value = '';
      }
    };
    leitor.readAsText(arquivo);
  });

  // ===== Render geral =====
  function renderizarTudo() {
    renderizarMes();
    renderizarContas();
  }
</script>
</body>
</html>
