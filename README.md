# Gift Me Time

**Presentes que viram tempo junto.** Uma experiência mobile-first para criar talões de momentos, presentear alguém e combinar o resgate de cada ticket.

## Experiência incluída
- Três coleções: Romântico, Amizade e Especial.
- Criação de talões com capa, mensagem e tickets personalizados.
- Talões verticais com estados disponível, aguardando aprovação e utilizado.
- Pedidos de resgate: só quem criou o presente pode aprovar ou recusar.
- Sugestões de alteração enviadas pelo destinatário; a versão original só muda após aprovação de quem criou.
- Compartilhamento por link ou menu nativo do dispositivo (inclui WhatsApp via compartilhamento).
- Áreas de início, criar talão, recebidos, enviados, atividades e perfil.
- Busca, filtros, indicadores e prévia do talão.
- Dados demonstrativos persistidos no navegador via localStorage.

## Rodar localmente
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Importante: etapa demonstrativa
O produto visual e os fluxos de interface estão implementados com dados locais de demonstração. O cadastro/login mostrado é uma prévia e **não autentica usuários de verdade**. Links compartilhados nesta versão são demonstrativos e não concedem acesso privado em outro dispositivo. Para privacidade real, múltiplos usuários, convites seguros, armazenamento compartilhado, aprovação transacional e recuperação de conta, conectar autenticação e banco de dados (ex.: Supabase), políticas de acesso por remetente/destinatário e serviço de e-mail antes de produção.

Hotmart e Gmail permanecem fora desta etapa, conforme o escopo acordado.
