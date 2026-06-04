<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Recuperação de Senha</h1><h2>Endpoint</h2><p>POST /recuperar-senha</p><hr><h1>Técnica Utilizada</h1><p>Particionamento de Equivalência</p><hr><h1>Partições de Equivalência</h1>
Índice | Partição | Resultado Esperado
-- | -- | --
P1 | Email inválido | Retornar erro
P2 | Usuário inexistente | Usuário não encontrado
P3 | Email válido | Link enviado

<hr><h1>Casos de Teste</h1><h2>CT01 — Email inválido</h2><pre><code class="language-json">{
  "email": "usuarioemail.com"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-txt">Email inválido
</code></pre><hr><h2>CT02 — Usuário inexistente</h2><pre><code class="language-json">{
  "email": "naocadastrado@fastrh.com"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-txt">Usuário não encontrado
</code></pre><hr><h2>CT03 — Email válido</h2><pre><code class="language-json">{
  "email": "usuario@fastrh.com"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-txt">Link enviado com sucesso
</code></pre></body></html><!--EndFragment-->
</body>
</html>