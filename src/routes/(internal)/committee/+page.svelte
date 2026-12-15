<script lang="ts">
  import { asset } from "$app/paths";
  import {
    H1,
    H4,
    Section,
    SectionHeader,
    SectionMain,
    Text,
  } from "@computational-biology-aachen/design";
</script>

<svelte:head>
  <title>Scientific Committee - 2027 Photosynthesis School</title>
</svelte:head>

<SectionHeader>
  <H1 color="light">Scientific Committee</H1>
</SectionHeader>

<SectionMain align="start">
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Anna Matuszyńska"
        width="526"
        height="656"
        fetchpriority="high"
      />
      <div>
        <H1 color="primary">Prof. Dr. Anna Matuszyńska</H1>
        <H4 color="secondary">Computational Life Science</H4>
        <H4 color="secondary">Department of Biology</H4>
        <H4 color="secondary">RWTH Aachen University Germany</H4>
        <Text>
          Prof. Anna is a highly skilled mathematician who holds a second
          diploma in pharmacy. Her expertise lies in the development of dynamic
          models for biological processes. She completed her mathematics degree
          at Gdansk University of Technology in 2011 and gained valuable
          experience as a cost allocation specialist in a liability portfolio
          company prior to pursuing further education. In 2016, Prof. Anna
          obtained her PhD in computational biology from Heinrich-Heine
          University Düsseldorf. Her doctoral research focused on computational
          models pertaining to the light acclimation of photosynthetic
          organisms. Since November 2021, Prof. Anna has been serving as a
          professor at RWTH Aachen University, where she leads a computational
          life science lab. Her research team utilizes a variety of
          computational techniques to explore diverse areas, including in silico
          investigations of photosynthesis (ranging from plants to algae and
          cyanobacteria), carbon metabolism, cell bioenergetics, and organism
          interactions. Additionally, Prof. Anna actively engages in public
          dissemination of her work and participates in outreach activities. She
          is a passionate advocate for open science, promoting transparency and
          accessibility in research. Alongside her professional endeavors, Prof.
          Anna cherishes her role as a mother to two remarkable children.
        </Text>
      </div>
    </div>
  </Section>
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Tomas Morosinotto"
        width="526"
        height="656"
        loading="lazy"
        decoding="async"
      />
      <div>
        <H1 color="primary">Prof. Dr. Tomas Morosinotto</H1>
        <Text>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad
          minim veniam, quis nostrud exercitation ullamco laboris nisi ut
          aliquip ex ea commodo consequat. Duis aute irure dolor in
          reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
          pariatur. Excepteur sint occaecat cupidatat non proident, sunt in
          culpa qui officia deserunt mollit anim id est laborum
        </Text>
      </div>
    </div>
  </Section>
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Tomas Morosinotto"
        width="526"
        height="656"
        loading="lazy"
        decoding="async"
      />
      <div>
        <H1 color="primary">Prof. Dr. Tomas Morosinotto</H1>
        <Text>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad
          minim veniam, quis nostrud exercitation ullamco laboris nisi ut
          aliquip ex ea commodo consequat. Duis aute irure dolor in
          reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
          pariatur. Excepteur sint occaecat cupidatat non proident, sunt in
          culpa qui officia deserunt mollit anim id est laborum
        </Text>
      </div>
    </div>
  </Section>
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Giorgio Perin"
        width="526"
        height="656"
        loading="lazy"
        decoding="async"
      />
      <div>
        <H1 color="primary">Prof. Dr. Tomas Morosinotto</H1>
        <Text>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad
          minim veniam, quis nostrud exercitation ullamco laboris nisi ut
          aliquip ex ea commodo consequat. Duis aute irure dolor in
          reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
          pariatur. Excepteur sint occaecat cupidatat non proident, sunt in
          culpa qui officia deserunt mollit anim id est laborum
        </Text>
      </div>
    </div>
  </Section>
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Nicoletta Liguori"
        width="526"
        height="656"
        loading="lazy"
        decoding="async"
      />
      <div>
        <H1 color="primary">Prof. Dr. Nicoletta Liguori</H1>
        <Text>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad
          minim veniam, quis nostrud exercitation ullamco laboris nisi ut
          aliquip ex ea commodo consequat. Duis aute irure dolor in
          reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
          pariatur. Excepteur sint occaecat cupidatat non proident, sunt in
          culpa qui officia deserunt mollit anim id est laborum
        </Text>
      </div>
    </div>
  </Section>
  <Section pad="no">
    <div class="row">
      <img
        src={asset("anna.png")}
        alt="Prof. Dr. Julie Zedler"
        width="526"
        height="656"
        loading="lazy"
        decoding="async"
      />
      <div>
        <H1 color="primary">Prof. Dr. Julie Zedler</H1>
        <Text>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
          eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad
          minim veniam, quis nostrud exercitation ullamco laboris nisi ut
          aliquip ex ea commodo consequat. Duis aute irure dolor in
          reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla
          pariatur. Excepteur sint occaecat cupidatat non proident, sunt in
          culpa qui officia deserunt mollit anim id est laborum
        </Text>
      </div>
    </div>
  </Section>
</SectionMain>

<style>
  img {
    display: block;
    width: 100%;
    max-width: 25rem;
    margin: 0 auto 1rem;
  }
  .row {
    display: grid;
    grid-template-columns: 1fr;
    width: 100%;
    gap: 2rem;
    align-items: center;
  }

  @media (min-width: 64rem) {
    .row {
      grid-template-columns: 1fr 1fr;
      margin: 2rem 0;
    }
  }
</style>
