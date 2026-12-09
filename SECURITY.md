# Säkerhet / Security

Hittar du ett säkerhetsproblem i Fantasy Kalkylator eller i uppdateringarna här?

**Skriv inte om det öppet.** Använd i stället fliken **Security → Report a vulnerability** i det här
repot. Då ser bara ägaren rapporten. Beskriv vad du hittade och hur det kan upprepas.

Found a security problem? Please do not post it publicly. Use **Security → Report a vulnerability**
in this repository so that only the owner can see it.

## Vad som skyddar uppdateringarna

Varje uppdatering är signerad med en Ed25519-nyckel som bara finns hos utgivaren. Appen installerar
ingenting som inte är signerat med den nyckeln, och aldrig en äldre version än den som redan finns.
