<script lang="ts">
    import env from "$lib/env";
    import { t } from "$lib/i18n/translations";

    import SectionHeading from "$components/misc/SectionHeading.svelte";
</script>

<section id="general">
<SectionHeading
    title={$t("about.heading.general")}
    sectionId="general"
/>

la politique de confidentialité de cobalt est simple : nous ne collectons ni ne stockons rien sur vous.
ce que vous faites ne regarde que vous, pas nous ou quelqu'un d'autre.

ces conditions ne s'appliquent que lors de l'utilisation de l'instance officielle de cobalt.
dans d'autres cas, vous devrez peut-être contacter l'hébergeur de l'instance pour des informations précises.
</section>

<section id="local">
<SectionHeading
    title={$t("about.heading.local")}
    sectionId="local"
/>

les outils qui utilisent le traitement sur l'appareil fonctionnent hors ligne, localement,
et n'envoient jamais de données traitées nulle part.
ils sont explicitement marqués comme tels quand c'est applicable.
</section>

<section id="saving">
<SectionHeading
    title={$t("about.heading.saving")}
    sectionId="saving"
/>

lors de l'utilisation de la fonctionnalité de sauvegarde, cobalt peut avoir besoin de proxifier ou remuxer/transcoder des fichiers.
si c'est le cas, alors un tunnel temporaire est créé à cette fin
et des informations minimales requises sur le média sont stockées pendant 90 secondes.

sur une instance cobalt officielle & non modifiée,
**toutes les données de tunnel sont chiffrées avec une clé à laquelle seul l'utilisateur final a accès**.

les données de tunnel chiffrées peuvent inclure :
- le nom du service d'origine.
- les URLs originales pour les fichiers média.
- les arguments internes nécessaires pour différencier entre les types de traitement.
- métadonnées minimales de fichier (nom de fichier généré, titre, auteur, année de création, info de copyright).
- informations minimales sur la requête originale qui peuvent être utilisées en cas d'échec d'URL pendant le processus de tunnel.

ces données sont purgées irréversiblement de la RAM du serveur après 90 secondes.
personne n'a accès aux données de tunnel en cache, même les propriétaires d'instance,
tant que le code source de cobalt n'est pas modifié.

les données média des tunnels ne sont jamais stockées/mises en cache nulle part.
tout est traité en direct, même pendant le remuxage et le transcodage.
les tunnels cobalt fonctionnent comme un proxy anonyme.

si votre appareil supporte le traitement local,
alors les infos de tunnel chiffrées incluent beaucoup moins d'infos, car elles sont retournées au client à la place.

voir le [code source associé sur github](https://github.com/imputnet/cobalt/tree/main/api/src/stream)
pour en savoir plus sur son fonctionnement.
</section>

<section id="encryption">
<SectionHeading
    title={$t("about.heading.encryption")}
    sectionId="encryption"
/>

les données de tunnel temporairement stockées sont chiffrées en utilisant le standard AES-256.
les clés de déchiffrement sont seulement incluses dans le lien d'accès et jamais loggées/mises en cache/stockées nulle part.
seul l'utilisateur final a accès au lien & aux clés de chiffrement.
les clés sont générées de manière unique pour chaque tunnel demandé.
</section>

{#if env.PLAUSIBLE_ENABLED}
<section id="plausible">
<SectionHeading
    title={$t("about.heading.plausible")}
    sectionId="plausible"
/>

nous utilisons [plausible](https://plausible.io/) pour obtenir un nombre approximatif
d'utilisateurs actifs de cobalt, entièrement anonymement. aucune information identifiable sur
vous ou vos requêtes n'est jamais stockée. toutes les données sont anonymisées et agrégées.
nous auto-hébergeons et gérons l'[instance plausible](https://{env.PLAUSIBLE_HOST}/) que cobalt utilise.

plausible n'utilise pas de cookies et est entièrement conforme au GDPR, CCPA et PECR.

si vous souhaitez vous désinscrire des analyses anonymes, vous pouvez le faire dans les [paramètres de confidentialité](/settings/privacy#analytics).
si vous vous désinscrivez, le script plausible ne sera pas chargé du tout.

[en savoir plus sur l'engagement de plausible envers la confidentialité](https://plausible.io/privacy-focused-web-analytics).
</section>
{/if}

<section id="cloudflare">
<SectionHeading
    title={$t("about.heading.cloudflare")}
    sectionId="cloudflare"
/>

nous utilisons les services cloudflare pour :
- protection ddos & abus.
- protection bot (cloudflare turnstile).
- hébergement & déploiement de l'application web rendue statiquement (cloudflare workers).

tout ceci est requis pour fournir la meilleure expérience pour tous.
cloudflare est le fournisseur le plus privé & fiable pour toutes les solutions mentionnées que nous connaissons.

cloudflare est entièrement conforme au GDPR et HIPAA.

[en savoir plus sur l'engagement de cloudflare envers la confidentialité](https://www.cloudflare.com/trust-hub/privacy-and-data-protection/).
</section>
