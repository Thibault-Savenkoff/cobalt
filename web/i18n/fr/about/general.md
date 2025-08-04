<script lang="ts">
    import { t } from "$lib/i18n/translations";
    import { contacts, docs } from "$lib/env";

    import SectionHeading from "$components/misc/SectionHeading.svelte";
</script>

<section id="summary">
<SectionHeading
    title={$t("about.heading.summary")}
    sectionId="summary"
/>

cobalt vous aide à sauvegarder n'importe quoi depuis vos sites web favoris : vidéos, audio, photos ou gifs. collez simplement le lien et c'est parti !

aucune publicité, traqueur, paywall ou autre absurdité. juste une application web pratique qui fonctionne partout, quand vous en avez besoin.
</section>

<section id="motivation">
<SectionHeading
    title={$t("about.heading.motivation")}
    sectionId="motivation"
/>

cobalt a été créé pour le bénéfice public, pour protéger les gens des publicités et malwares poussés par des téléchargeurs alternatifs.
nous croyons que les meilleurs logiciels sont sûrs, ouverts et accessibles. tous les projets imput suivent ces principes de base.
</section>

<section id="privacy-efficiency">
<SectionHeading
    title={$t("about.heading.privacy_efficiency")}
    sectionId="privacy-efficiency"
/>

toutes les requêtes vers le backend sont anonymes et toutes les informations sur les tunnels de fichiers potentiels sont chiffrées.
nous avons une politique de zéro log stricte et ne stockons ou ne suivons *rien* sur les individus.

si une requête nécessite un traitement supplémentaire, comme du remuxage ou du transcodage, cobalt traite les médias
directement sur votre appareil. ceci assure la meilleure efficacité et confidentialité.

si votre appareil ne supporte pas le traitement local, alors le traitement en direct basé sur le serveur est utilisé à la place.
dans ce scénario, les médias traités sont streamés directement au client, sans jamais être stockés sur le disque du serveur.

vous pouvez [activer le tunneling forcé](/settings/privacy#tunnel) pour booster la confidentialité encore plus.
quand activé, cobalt tunnelera tous les fichiers téléchargés, pas seulement ceux qui le requièrent.
personne ne saura d'où vous téléchargez quelque chose, même votre fournisseur réseau.
tout ce qu'ils verront c'est que vous utilisez une instance cobalt.
</section>

<section id="community">
<SectionHeading
    title={$t("about.heading.community")}
    sectionId="community"
/>

cobalt est utilisé par d'innombrables artistes, éducateurs et créateurs de contenu pour faire ce qu'ils aiment.
nous sommes toujours en ligne avec notre communauté et travaillons ensemble pour rendre cobalt encore plus utile.
n'hésitez pas à [rejoindre la conversation](/about/community) !

nous croyons que l'avenir d'internet est ouvert, c'est pourquoi cobalt est
[source first](https://sourcefirst.com/) et [facilement auto-hébergeable]({docs.instanceHosting}).

si votre ami héberge une instance de traitement, demandez-lui simplement un domaine et [ajoutez-le dans les paramètres d'instance](/settings/instances#community).

vous pouvez consulter le code source et contribuer [sur github]({contacts.github}) à tout moment.
nous accueillons toutes les contributions et suggestions !
</section>
