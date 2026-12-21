<script lang="ts">
  import { onMount } from "svelte";
  import { page } from "$app/state";

  const redirects: Record<string, string> = {
    "now-we-are-talking": "https://youtube.com/shorts/QI44ihdYD9k",
    "i-was-a-kid": "https://youtube.com/shorts/5w_sI-x6FjA",
    gwen: "https://youtu.be/RN10wnoPqJ0?t=8s",
  };

  onMount(() => {
    const slug = page.params.slug ?? "";
    const userAgent = navigator.userAgent;

    const isCrawler =
      /Discordbot|bot|crawler|spider|facebookexternalhit|Twitterbot|LinkedInBot/i.test(
        userAgent,
      );

    if (isCrawler) return;

    let destination = redirects[slug];

    if (slug === "r") {
      const keys = ["now-we-are-talking", "i-was-a-kid"];
      const randomKey = keys[Math.floor(Math.random() * keys.length)];
      destination = redirects[randomKey];
    }

    if (!destination) {
      return;
    }

    window.location.replace(destination);
  });
</script>

<svelte:head>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>
