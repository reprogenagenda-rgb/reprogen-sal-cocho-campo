# Cocho Campo 1.4.0

[Abra o Campo](https://reprogenagenda-rgb.github.io/reprogen-sal-cocho-campo/).

1. Conectado à internet, abra Login e informe chave da fazenda, usuário e PIN. O app baixa a base ao entrar.
2. Confira a base. Registre os lançamentos mesmo sem sinal.
3. Na aba Fila, use Sincronizar pendentes quando houver internet. Se a sessão expirar, entre com o mesmo usuário.
4. Após a confirmação de cochos na Central, atualize a base.

Não apague os dados do navegador com lançamentos pendentes. A fila fica no aparelho e pode ser exportada. Sair limpa a base e mantém a fila. Use um aparelho protegido.

O envio usa cocho_enviar no Supabase. As migrações e testes ficam no repositório da Central. O SDK supabase-js 2.89.0 está incluído em vendor.
Na tela Lançar, escolha o cocho, o produto e o peso. Use Salvar com GPS. O app tenta enviar ao recuperar a conexão e a cada minuto com o app aberto. Em Registros, confira a fila e use Enviar pendentes para tentar manualmente.
