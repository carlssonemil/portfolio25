<template>
  <Section>
    <Inset format>
      <h2>About</h2>
      <p>
        Software engineer from Sweden 🇸🇪. Currently at
        <TextLink
          favicon="/assets/favicons/fortnox.png"
          href="https://www.fortnox.se/"
          title="Fortnox"
        />, previously at
        <TextLink
          favicon="/assets/favicons/boardeaser.png"
          href="https://www.boardeaser.com/"
          title="Boardeaser"
        />
        and
        <TextLink
          favicon="/assets/favicons/tieto.svg"
          href="https://www.tieto.com/en/"
          title="Tieto"
        />. I care about how things look, how they work, and how easy they are
        to use.
      </p>

      <h2>Side Projects</h2>
      <p class="mb-4!">
        A collection of some of my open-source side projects, more can be found
        on my
        <TextLink href="https://github.com/carlssonemil" title="GitHub" />.
      </p>
      <ProjectGrid class="md:mb-16" />
    </Inset>
  </Section>
</template>

<script setup>
import Inset from '@/components/Inset.vue'
import ProjectGrid from '@/components/ProjectGrid.vue'
import Section from '@/components/Section.vue'
import TextLink from '@/components/TextLink.vue'
</script>
