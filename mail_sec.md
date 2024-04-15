# Sécurité Mail

## SPF
l2-2.ephec-ti.be.       IN      TXT     "v=spf1 mx -all"

## DKIM

Pour obtenir le RR TXT pour le DKIM, il faut d'abord générer la paire de clé privée/publique à l'aide de la commande `docker exec -it mailserver setup config dkim`.

On peut ensuite trouver les clés dans le directory /docker-data/dms/config/opendkim.

On trouve le RR TXT ci-dessous qui est à placer dans la zone DNS pour mettre la clé publique à disposition des serveurs qui souhaitent vérifier la signature.

mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAqI4AGSUMUuUXD1I5IG/Cxnfs9m2+4vL6tlPK5OuTBFN0jnt7m9jA9QzE6SvX/PBqxjOWZXvhbohZGMNOLpf5EPEIHPCutXYuNL63v/l36JK9jfABehVlYH/sruaTNeqD3VCrHL6Ner+mv+5MSQHHvfpL$          "BZDa0cTRFTGt+kmtURBCiZUpcQ/2tK07N5L/yjGBdFJrPl3mB+MlyyQzwP8p0yctN9ZpIXcJ0jNj8Ny4dL9+/43q73icrk/h/Y5kr4KdB286eVKpPDjgxGm9jMLpYtPjEl5KXsFwIDAQAB" )

## DMARC

Pour obtenir le RR TXT DMARC, nous nous sommes aidé d'un formulaire qui a génré le RR à partir de données qu'on lui a donné.
_dmarc.l2-2.ephec-ti.be.        IN      TXT     "v=DMARC1; p=quarantine; rua=mailto:postmaster@l2-2.ephec-ti.be; ruf=mailto:postmaster@l2-2.ephec-ti.be; sp=none; ri=86400"