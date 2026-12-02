# Dependências Expo solicitadas

As três bibliotecas solicitadas já estão declaradas em `dependencies` no `package.json` e registradas no `package-lock.json`:

- `expo-print` — `~15.0.8`
- `expo-sharing` — `~14.0.8`
- `expo-image-picker` — `~17.0.11`

Para reinstalar as dependências após extrair o projeto, execute na pasta do projeto:

```bash
npm ci
npx expo install --check
npx expo start
```

Observação: a geração e o compartilhamento de relatórios já aparecem implementados em `src/services/reportService.js`. Em `app/(app)/profile.js`, o import do `expo-image-picker` existe, mas as chamadas para abrir a galeria ainda estão comentadas.
