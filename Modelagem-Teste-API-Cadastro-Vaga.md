<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Cadastro de Vaga</h1><h2>Endpoint</h2><p>POST /vaga</p><hr><h1>Técnica Utilizada</h1><p>Análise de Valor de Borda</p><hr><h1>Valores de Borda</h1>
Índice | Entrada | Resultado Esperado
-- | -- | --
VB1 | 2 caracteres | Erro
VB2 | 3 caracteres | Sucesso
VB3 | 100 caracteres | Sucesso
VB4 | 101 caracteres | Erro

<hr><h1>Casos de Teste</h1><h2>CT01 — Título inválido</h2><pre><code class="language-json">{
  "titulo": "TI",
  "descricao": "Vaga backend"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-txt">Título inválido
</code></pre><hr><h2>CT02 — Cadastro válido</h2><pre><code class="language-json">{
  "titulo": "Desenvolvedor Backend",
  "descricao": "Vaga Java"
}
</code></pre><p>Resultado esperado:</p><pre><code class="language-txt">Vaga cadastrada com sucesso
</code></pre></body></html><!--EndFragment-->
</body>
</html>