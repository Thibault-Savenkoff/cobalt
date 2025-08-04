<script lang="ts">
    import { contacts, docs, partners } from "$lib/env";
    import { t } from "$lib/i18n/translations";

    import SectionHeading from "$components/misc/SectionHeading.svelte";
    import BetaTesters from "$components/misc/BetaTesters.svelte";
</script>

<section id="imput">
<SectionHeading
    title="imput"
    sectionId="imput"
/>

cobalt est fait avec amour et soin par [imput](https://imput.net/) ❤️

nous sommes une petite équipe de deux gars, mais nous travaillons vraiment dur pour faire de super logiciels qui bénéficient à tous.
si vous aimez notre travail, veuillez considérer le soutenir sur la [page de don](/donate) !
</section>

<section id="testers">
<SectionHeading
    title={$t("about.heading.testers")}
    sectionId="testers"
/>

énorme merci à nos testeurs pour tester les mises à jour en avance et s'assurer qu'elles sont stables.
ils nous ont aussi aidés à livrer cobalt 10 !
<BetaTesters />

tous les liens sont externes et mènent à leurs sites web personnels ou réseaux sociaux.
</section>

<section id="partners">
<SectionHeading
    title={$t("about.heading.partners")}
    sectionId="partners"
/>

une portion de l'infrastructure de traitement de cobalt
est fournie par notre partenaire de longue date, [royalehosting.net]({partners.royalehosting}) !
</section>

<section id="meowbalt">
<SectionHeading
    title={$t("general.meowbalt")}
    sectionId="meowbalt"
/>

meowbalt est la mascotte rapide de cobalt, un chat très expressif qui aime l'internet rapide.

tout l'art incroyable de meowbalt que vous voyez dans cobalt
a été fait par [GlitchyPSI](https://glitchypsi.xyz/).
il est aussi le créateur original du personnage.

imput détient les droits légaux sur le design du personnage de meowbalt,
mais pas les œuvres d'art spécifiques qui ont été créées par GlitchyPSI.

nous aimons meowbalt, donc nous devons mettre quelques règles en place pour le protéger :
- vous ne pouvez pas utiliser le design du personnage de meowbalt sous toute forme qui n'est pas du fan art.
- vous ne pouvez pas utiliser le design ou les œuvres d'art de meowbalt commercialement.
- vous ne pouvez pas utiliser le design ou les œuvres d'art de meowbalt dans vos propres projets.
- vous ne pouvez pas utiliser ou modifier les œuvres d'art de GlitchyPSI de meowbalt sous toute forme.

si vous créez du fan art de meowbalt, veuillez le partager dans
[notre serveur discord](/about/community), nous aimerions le voir !
</section>

<section id="licenses">
<SectionHeading
    title={$t("about.heading.licenses")}
    sectionId="licenses"
/>

le code de l'API cobalt (serveur de traitement) est open source et sous licence [AGPL-3.0]({docs.apiLicense}).

le code du frontend cobalt est [source first](https://sourcefirst.com/) et est sous licence [CC-BY-NC-SA 4.0]({docs.webLicense}).

nous avons dû rendre le frontend source first pour arrêter les profiteurs de tirer profit de notre travail
& de créer des clones malveillants qui trompent les gens et nuisent à notre identité publique.
autre que l'usage commercial, il suit les mêmes principes que de nombreuses licences open source.

nous dépendons de nombreuses bibliothèques open source, mais créons & distribuons aussi les nôtres.
vous pouvez voir la liste complète des dépendances sur [github]({contacts.github}) !
</section>
