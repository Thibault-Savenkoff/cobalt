<script lang="ts">
    import { t } from "$lib/i18n/translations";
    import SectionHeading from "$components/misc/SectionHeading.svelte";
</script>

<section id="general">
<SectionHeading
    title={$t("about.heading.general")}
    sectionId="general"
/>

ces conditions ne s'appliquent que lors de l'utilisation de l'instance officielle de cobalt.
dans d'autres cas, vous devrez peut-être contacter l'hébergeur de l'instance pour des informations précises.
</section>

<section id="saving">
<SectionHeading
    title={$t("about.heading.saving")}
    sectionId="saving"
/>

la fonctionnalité de sauvegarde simplifie le téléchargement de contenu depuis internet
et nous n'assumons aucune responsabilité pour l'usage qui est fait du contenu sauvegardé.

les serveurs de traitement opèrent comme des proxies avancés et n'écrivent jamais de contenu demandé sur le disque.
tout est géré en RAM et purgé définitivement une fois le tunnel terminé.
nous n'avons aucun log de téléchargement et ne pouvons identifier personne.

vous pouvez en apprendre plus sur le fonctionnement des tunnels dans la [politique de confidentialité](/about/privacy).
</section>

<section id="responsibility">
<SectionHeading
    title={$t("about.heading.responsibility")}
    sectionId="responsibility"
/>

vous (utilisateur final) êtes responsable de ce que vous faites avec nos outils, comment vous utilisez et distribuez le contenu résultant.
soyez attentifs lors de l'utilisation du contenu d'autrui et créditez toujours les créateurs originaux.
assurez-vous de ne violer aucune condition ou licence.

lorsque utilisé à des fins éducatives, citez toujours les sources et créditez les créateurs originaux.

l'usage équitable et les crédits bénéficient à tous.
</section>

<section id="abuse">
<SectionHeading
    title={$t("about.heading.abuse")}
    sectionId="abuse"
/>

nous n'avons aucun moyen de détecter automatiquement les comportements abusifs car cobalt est entièrement anonyme.
cependant, vous pouvez nous signaler de telles activités par email et nous ferons de notre mieux pour nous conformer manuellement : abuse[at]imput.net

**cet email n'est pas destiné au support utilisateur, vous n'obtiendrez pas de réponse si votre préoccupation n'est pas liée à l'abus.**

si vous rencontrez des problèmes, vous pouvez demander du support via toute méthode préférée sur [la page communauté](/about/community).
</section>
