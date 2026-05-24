Projeto revisado para o bot gerar IPA unsigned no GitHub Actions.

Correções feitas:
1. Workflows antigos foram movidos para .github/workflows_disabled para não rodarem junto.
2. Foi criado só um workflow ativo: .github/workflows/build_unsigned_ipa.yml
3. O workflow usa actions oficiais válidas: checkout@v4 e upload-artifact@v4.
4. O workflow recompõe as dependências que vinham vazias no ZIP: Roxas, AltSign, libimobiledevice, libplist, libusbmuxd, libimobiledevice-glue, minimuxer, em_proxy, MarkdownAttributedString e apps-v2.json.
5. O build usa scheme SideStore, projeto AltStore.xcodeproj e CODE_SIGNING_ALLOWED=NO para gerar IPA unsigned.
6. O workflow empacota Payload/*.app em SideStore-unsigned.ipa e envia como artifact.

Se ainda falhar, o erro real estará dentro do artifact build-xcode.log. Sem esse log do GitHub não dá para saber qual arquivo Swift/Xcode quebrou no runner.
