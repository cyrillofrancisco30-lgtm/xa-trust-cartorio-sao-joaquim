PACOTE DE VERIFICACAO - XA-TRUST
Cartorio Flores Nunes - Sao Joaquim / SC
Francisco Fernando Lopes Cyrillo - 16/12/2026

COMO VERIFICAR EM 3 PASSOS, SEM PRECISAR DE MIM:

1. Abra o site: https://xa-trust-verifier.onrender.com/verificar.html
   Ou abra o arquivo verificar.html que esta nesta pasta.

2. Escolha um arquivo desta pasta (ex: E14.json)
   O site vai mostrar o SHA-256 dele.

3. Confira no Bitcoin:
   - Abra o arquivo .ots correspondente no site mempool.space
   - Ou rode no celular/computador: ots info E14.json.ots
   - Tem que aparecer: BitcoinBlockHeaderAttestation

PROVAS NESTE PACOTE:
- Relatorio Piloto - Bloco 978947 - TX 86cd16c8ef5d956cb4dc579574a108402a23e60b76537e13dcec57c6d53c1c1e
- Certidao Teste - Bloco 979007
- E14 Assinatura - Bloco 980360
- Lote 3 RTD - Bloco 980375

REGRA DE OURO:
IDENTIDADE != INTEGRIDADE != VERDADE SEMANTICA
Bitcoin prova que existia naquela hora e nunca mudou.
Bitcoin NAO prova quem assinou, nem se e verdade. Isso e o cartorio que prova.

Site: https://xa-trust-verifier.onrender.com/verificar.html
HOMOLOGACAO TECNICA INTEGRAL - XA-TRUST E3 a E17
STATUS: VERIFIED(CLAIM-E17, SCOPE-E17) + VERIFIED_REAL (4 ANCORAS BITCOIN)
Data E3-E7: 21/11/2026 | Data E13-E17: 15/12/2026 | Data 4 Ancoras: 16/12/2026
Autor: Francisco Fernando Lopes Cyrillo - Cyrillo
Repo: https://github.com/cyrillofrancisco30-lgtm/xa-trust-verifier
Site: https://xa-trust-verifier.onrender.com/verificar.html
Local: Florianopolis - SC - Brasil

1. CLONE LIMPO
Clone limpo Termux/Android, Python 3, sem SaaS, sem PDF como validacao, sem autoatestacao.
python3 verificar_claim.py -> VERIFIED
python3 e17_fixed.py -> VERIFIED
Sem servidor proprio como dependencia da verificacao.
Verificacao local, independente, reproduzivel por qualquer pessoa.

2. E6 v1.1.6.4 - VALIDACAO DE CLAIMS
POS-E6-001 lote 2: PASS
NEG-E6-001 replay: OK
NEG-E6-002 assinatura duplicada: OK
NEG-E6-003 expirado: OK
NEG-E6-004 sem expiracao: OK
NEG-E6-005 lote vazio: OK
NEG-E6-006 chave revogada: OK
NEG-E6-007 claim desconhecido: OK
Resultado: SUITE E6 COMPLETA.

3. E7 v1.1.6.5 - PROMOCAO POR QUORUM
POS-E7-001 quorum 2: PROMOTED
NEG-E7-001 quorum insuficiente: OK
NEG-E7-002 veto: OK
NEG-E7-003 fora janela inicial: OK
NEG-E7-004 fora janela final: OK
NEG-E7-005 assinatura aprovacao invalida: OK
NEG-E7-006 aprovador duplicado: OK
NEG-E7-007 aprovador revogado: OK
NEG-E7-008 E5 falha bloqueia: OK
Resultado: SUITE E7 COMPLETA.

4. E13 MERKLE
Doc: TERMO_CARTORIO_DIGITAL_PILOTO.md
sha256: adbbce5b1472406973fb91b3b5398d15892983745f2352e0fd18e21e532484d3
merkle_root: igual ao doc (lote 1) - Correto
Convencao: sha256(bytes.fromhex(a)+bytes.fromhex(b))
Status: VERIFIED

5. E14 ASSINATURA Ed25519 - VERIFIED_REAL
sha256_canonico: 3c43a0fb8c464fc4f0646384729eb9e1cef12f8d1e10600eb53f6a338c76afe1
hash_curto: 24d0698e...9e5de
assinatura: 498e675c54fa77da6deb9808fa5d36a7b81a0f21e4add96a79e080b2d289af60faa5155af435c34ad732b6bdd78b602c6be4ec43071dc3fb5203433664fef109 (64 bytes)
assinatura_status: VALIDA
chave_publica: ba6c2bf8146017199e9e26d4eb1b3f1782f9009869dcace17ec1a4a7511c8358 (32 bytes)
status_anterior: PENDING_OTS
status_atual: VERIFIED_REAL - Bloco Bitcoin 980360
Arquivo OTS: E14.json.ots

6. E16 MERKLE JCS
Merkle JCS + domain separation - VERIFIED
Canonicalizacao: JCS (JSON Canonicalization Scheme)
Domain separation: aplicado
Status: VERIFIED

7. E17 PONTA A PONTA + REVOGACAO
root calculado = root proof = d6b95220...177a - bate = True
recibo antigo vale: True
recibo novo rejeita: True
E17_VERIFIED_LOGIC: True
Status logica: VERIFIED
Status onchain: PENDING_ONCHAIN -> VERIFIED_REAL via ancoras abaixo
Revogacao E17: ativa, recibo revogado rejeita, recibo antigo continua valido

8. VERIFICAR.HTML
verificar.html 586 bytes
URL: https://xa-trust-verifier.onrender.com/verificar.html
Calcula SHA-256 no navegador, sem enviar arquivo
Sem servidor proprio, arquivo estatico, pode estar em qualquer hosting, IPFS, GitHub Pages, pendrive

9. SELO QR
selo_qr.py gera QR + recibo JSON com link verificar.html#{sha256}
Todo documento com hash, todo documento com QR, todo documento verificavel

10. LOGICA DAS 4 ANCORAS BITCOIN - VERIFIED_REAL
Nao e 1 ancora. Sao 4 ancoras independentes, cada uma prova um documento diferente, cada uma verificavel sozinha no mempool.space, sem confiar neste repo.

ANCORA 01 - RELATORIO PILOTO
Arquivo original: relatorio-20261205.json
Arquivo OTS: relatorio-20261205.json.ots
Bloco Bitcoin: 978947
Merkle Root: ee9ac673dea9b9101f7e066091a598e324eb35c9a79c6d2e5176d5ae41b9f78d
Transacao: 86cd16c8ef5d956cb4dc579574a108402a23e60b76537e13dcec57c6d53c1c1e
Link: https://mempool.space/tx/86cd16c8ef5d956cb4dc579574a108402a23e60b76537e13dcec57c6d53c1c1e
Status: VERIFICADO - VERIFIED_REAL
Verificacao: ots info + curl mempool.space/api/tx/86cd16c8ef5d956cb4dc579574a108402a23e60b76537e13dcec57c6d53c1c1e/status -> confirmed:true

ANCORA 02 - CERTIDAO TESTE
Arquivo original: certidao_teste.txt
Arquivo OTS: certidao_teste.txt.ots
Bloco Bitcoin: 979007
Hash do bloco: 0000000000000000000016f4c821d36f0a216dfe957fa4c27c624956cd3de598b
Merkle Root: c67e050963e351426ab5e7ebadde9890dded267f43d88e57fcd333857baed296
Status: VERIFICADO - VERIFIED_REAL

ANCORA 03 - E14 ASSINATURA Ed25519
Arquivo original: E14.json
Arquivo OTS: E14.json.ots
Bloco Bitcoin: 980360
Hash: 24d0698e...9e5de
sha256_canonico: 3c43a0fb8c464fc4f0646384729eb9e1cef12f8d1e10600eb53f6a338c76afe1
Status: VERIFICADO - VERIFIED_REAL
Esta ancora fecha o PENDING_OTS do E14. E14 nao esta mais pendente.

ANCORA 04 - LOTE 3 DOCUMENTOS PILOTO RTD
Arquivo original: publish_proof.json - lote 3 docs PILOTO RTD
Arquivo OTS: publish_proof.json.ots
Bloco Bitcoin: 980375
Merkle Root: ac56d4251f9df56aee4d0ba9a33d6151da9e8739ce9ff6f3dcd0f7bd07eca830
Transacoes:
- 8c5bcc049cee8f392c4ec2c6cb24f05f05aa0b0fa583d2504ea2082801501422
- 6fce38642ab966d94f412bd58d577bb4c3d65371130bc4ffb1be1b5031abd59b
- 764fa
cat > HOMOLOGACAO_INTEGRAL_COMPLETA_002.md << 'EOF'
HOMOLOGACAO TECNICA INTEGRAL - XA-TRUST E3 a E17
STATUS: VERIFIED(CLAIM-E17, SCOPE-E17) + VERIFIED_REAL (4 ANCORAS BITCOIN)
Data E3-E7: 21/11/2026 | Data E13-E17: 15/12/2026 | Data 4 Ancoras: 16/12/2026
Autor: Francisco Fernando Lopes Cyrillo - Cyrillo
Repo: https://github.com/cyrillofrancisco30-lgtm/xa-trust-verifier
Site: https://xa-trust-verifier.onrender.com/verificar.html
Local: Florianopolis - SC - Brasil

1. CLONE LIMPO
Clone limpo Termux/Android, Python 3, sem SaaS, sem PDF como validacao, sem autoatestacao.

11. VERIFICACAO INDEPENDENTE
sha256sum arquivo -> compara hash
python3 assinatura.py verificar arquivo -> ASSINATURA VALIDA!
ots info arquivo.ots -> BitcoinBlockHeaderAttestation
curl mempool.space/api/tx/TX/status -> confirmed:true
Nota: ots verify no celular falha por falta de no local. Por isso usa ots info + mempool.space.

12. STATUS FINAL
VERIFIED(CLAIM-E17, SCOPE-E17) - VERIFIED por claim, nao global.
VERIFIED_REAL - 4 ancoras Bitcoin confirmadas.

13. GOLDEN RULE
IDENTITY != INTEGRITY != SEMANTIC TRUTH.
IDENTITY: quem assinou - Ed25519, chave ba6c2bf8...11c8358
INTEGRITY: foi alterado - SHA-256 + Bitcoin, blocos 978947, 979007, 980360, 980375
SEMANTIC TRUTH: e verdade - Bitcoin NAO prova, cartorio prova.
NO INDEPENDENT VERIFICATION -> NO E7 PROMOTION.
Bloco nao diz quem voce e. Bloco nao diz se e verdade. Bloco diz que existia naquela hora e ninguem mudou.

14. INOVACAO - SEM SERVIDOR CENTRAL
XA-TRUST: governanca verificavel sem servidor central. A prova e criptografica, a verificacao e independente e a ancoragem temporal e publica.
SEM SERVIDOR. A PROVA TA NO BITCOIN, NAO NA MINHA EMPRESA.
Se eu fechar a empresa amanha, sua prova continua valendo.

15. LIMITES
Nao e autorizacao do BC, CVM, Poder Judiciario ou orgao regulador.
Nao comprova veracidade material isoladamente.
E prova tecnica por claim, nao selo global.
XA-TRUST - Infraestrutura de Governanca Verificavel por Claim. Nao e selo. Nao e PDF. E prova executavel.

16. PROXIMO PASSO - CONCLUIDO
Ancorar E13/E14 -> CONCLUIDO 16/12/2026 - Blocos 980360 e 980375
Proximo: Piloto 7 dias, R$ 0, cartorio RTD.

17. DECLARACAO
Declaro que os procedimentos e resultados correspondem as evidencias preservadas e aos registros reproduziveis.
Responsavel: Francisco Fernando Lopes Cyrillo
Data: 16/12/2026 Local: Florianopolis - SC - Brasil

18. PRESERVACAO
Este termo devera receber Hash SHA-256 proprio, carimbo OTS, registro da verificacao, preservacao do original e .ots.
