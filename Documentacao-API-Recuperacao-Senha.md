<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Recuperação de Senha</h1><h2>Endpoint</h2><p>POST /recuperar-senha</p><hr><h1>Descrição</h1><p>Responsável pelo envio de recuperação de senha.</p><hr><h1>Headers</h1>
Key | Value
-- | --
Content-Type | application/json

<hr><h1>Body</h1><pre><code class="language-json">{
  "email": "string"
}
</code></pre><hr><h1>Respostas</h1><h2>200 — Sucesso</h2><pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Link enviado com sucesso"
}
</code></pre><hr><h2>400 — Email inválido</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Email inválido"
}
</code></pre><hr><h2>404 — Usuário não encontrado</h2><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Usuário não encontrado"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>