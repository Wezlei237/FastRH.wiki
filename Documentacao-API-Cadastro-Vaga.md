<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Cadastro de Vaga</h1><h2>Endpoint</h2><p>POST /vaga</p><hr><h1>Headers</h1>
Key | Value
-- | --
Content-Type | application/json

<hr><h1>Body</h1><pre><code class="language-json">{
  "titulo": "string",
  "descricao": "string"
}
</code></pre><hr><h1>Respostas</h1><h2>201 — Sucesso</h2><pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Vaga cadastrada com sucesso"
}
</code></pre><hr><h2>400 — Título inválido</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Título inválido"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>