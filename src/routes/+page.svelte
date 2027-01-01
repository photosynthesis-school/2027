<script lang="ts">
  import { asset, resolve } from "$app/paths";
  import {
    Bold,
    Button,
    CollapseToBurger,
    H1,
    Hero,
    Navbar,
    NavItem,
    Row,
    Section,
    Text,
  } from "@computational-biology-aachen/design";
</script>

<svelte:head>
  <title>2027 Photosynthesis School</title>
  <!-- Hero paints hero.jpg as a CSS background, which the preload scanner
       can't discover; preload it at high priority since it is the LCP. -->
  <link
    rel="preload"
    href={asset("hero.jpg")}
    as="image"
    fetchpriority="high"
  />
</svelte:head>

<Navbar>
  {#snippet brand()}
    <span class="brand">Photosynthesis School 2027</span>
  {/snippet}
  <CollapseToBurger>
    <NavItem href={resolve("/")}>Home</NavItem>
    <NavItem href={resolve("committee")}>Scientific Committee</NavItem>
    <NavItem href={resolve("trainers")}>Trainers</NavItem>
    <NavItem href={resolve("participants")}>Participants</NavItem>
    <NavItem href={resolve("venue")}>Venue</NavItem>
    <NavItem href={resolve("info")}>Info</NavItem>
  </CollapseToBurger>
</Navbar>

<Hero src={asset("hero.jpg")}>
  <h1 class="hero-title">Photosynthesis School 2027</h1>
</Hero>

<Section
  variant="light"
  width="narrow"
>
  <H1 color="primary">Photosynthesis School 2027</H1>
  <Text>Here we will add some description</Text>
  <Text><Bold>When?</Bold> ...</Text>
  <Text><Bold>Where?</Bold> ...</Text>
  <Text><Bold>Registration opens?</Bold> ...</Text>
  <Text><Bold>Registration open until?</Bold>...</Text>
  <Row
    wrap
    gap="var(--space-3)"
  >
    <Button href={resolve("committee")}>Scientific committee</Button>
    <Button href={resolve("trainers")}>Trainers</Button>
    <Button href={resolve("participants")}>Participants</Button>
    <Button href={resolve("venue")}>Venue</Button>
    <Button href={resolve("info")}>General Info</Button>
    <Button disabled>Register</Button>
  </Row>
</Section>

<style>
  .brand {
    color: var(--color-primary);
    font-weight: 600;
    font-size: 1rem;
  }

  .hero-title {
    color: var(--color-bg);
    font-family: var(--font-sans);
    font-weight: 700;
    /* Fluid below ~26rem so "Photosynthesis" (≈7.6em wide) fits narrow phones
       instead of overflowing the hero's padding; 3rem from there up. */
    font-size: clamp(2rem, 0.25rem + 10.5vw, 3rem);
    padding: 0;
    margin: 0 0 0.5rem 0;
    max-width: 30rem;
  }

  @media (min-width: 64rem) {
    .hero-title {
      font-size: 5rem;
    }
  }
</style>
