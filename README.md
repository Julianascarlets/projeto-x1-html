<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>CRUD de Clientes</title>
<style>
body { font-family: Arial; margin: 20px; }
input, button { display: block; margin: 5px 0; padding: 5px; width: 300px; }
.cliente { border: 1px solid #ccc; padding: 10px; margin: 5px 0; }
button.edit { background: #007BFF; color: white; }
button.delete { background: #E74C3C; color: white; }
</style>
</head>
<body>

<h1>Cadastro de Clientes</h1>
<form id="formCliente">
<input type="hidden" id="index">
<input type="text" id="nome" placeholder="Nome" required>
<input type="text" id="telefone" placeholder="Telefone">
<input type="text" id="tipoAcesso" placeholder="Tipo de acesso">
<button type="submit">Salvar</button>
</form>

<h2>Clientes</h2>
<div id="lista"></div>

<script>
const API = "/api/clientes";
let clientes = [];

function listar() {
    fetch(API).then(r=>r.json()).then(data=>{
        clientes = data;
        const div = document.getElementById("lista");
        div.innerHTML = "";
        data.forEach((c,i)=>{
            const cdiv = document.createElement("div");
            cdiv.className="cliente";
            cdiv.innerHTML = `${c.nome} | ${c.telefone} | ${c.tipoAcesso} 
                <button class="edit" onclick="editar(${i})">Editar</button>
                <button class="delete" onclick="excluir(${i})">Excluir</button>`;
            div.appendChild(cdiv);
        });
    });
}

document.getElementById("formCliente").addEventListener("submit", e=>{
    e.preventDefault();
    const idx = document.getElementById("index").value;
    const cliente = {
        nome: document.getElementById("nome").value,
        telefone: document.getElementById("telefone").value,
        tipoAcesso: document.getElementById("tipoAcesso").value
    };
    if(idx===""){
        fetch(API,{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify(cliente)})
        .then(()=>listar());
    } else {
        fetch(`${API}/${idx}`,{method:"PUT",headers:{"Content-Type":"application/json"},body:JSON.stringify(cliente)})
        .then(()=>listar());
        document.getElementById("index").value="";
    }
    document.getElementById("formCliente").reset();
});

function editar(i){
    document.getElementById("index").value = i;
    document.getElementById("nome").value = clientes[i].nome;
    document.getElementById("telefone").value = clientes[i].telefone;
    document.getElementById("tipoAcesso").value = clientes[i].tipoAcesso;
}

function excluir(i){
    fetch(`${API}/${i}`,{method:"DELETE"}).then(()=>listar());
}

listar();
</script>

</body>
</html>
