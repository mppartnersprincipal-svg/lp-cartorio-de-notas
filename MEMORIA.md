# MEMORIA — LP 5º Tabelionato de Notas de Goiânia

## Onde parou
- 21/12/2026: horário de atendimento atualizado para **segunda a sexta, das 9h às 17h** (Provimento nº 216), em todos os lugares do site. Alteração feita no código local, ainda sem commit e sem deploy.

## Falta
- Commit + push na `main` para publicar na Vercel (o Pedro decide)
- Conferir se o Perfil da Empresa no Google (Google Meu Negócio) também está com 9h–17h

## Decisões
- Horário oficial: Seg–Sex 9h–17h; sábados, domingos e feriados fechado (Provimento nº 216)

## Onde o horário aparece (mudar todos juntos)
- `app/data/siteData.js` (`CONTACT.hours`)
- `app/components/Navbar/Navbar.jsx` (barra do topo)
- `app/components/ContactSection/ContactSection.jsx` (seção Contato)
- `app/components/Footer/Footer.jsx` (rodapé)

## Acessos
- Deploy: Vercel, ligado ao GitHub (`main` = produção)

## Histórico
- 21/12/2026: horário 8h–17h → 9h–17h (Provimento nº 216)
