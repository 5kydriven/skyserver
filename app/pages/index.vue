<script setup lang="ts">
useSeoMeta({
  title: 'SKYSERVER Homelab',
  description: 'SKYSERVER homelab services',
})

const services = [
  {
    title: 'Coolify',
    description: 'Deployment control · protected',
    to: 'https://coolify.skydriven.xyz',
  },
  {
    title: 'Ente',
    description: 'Photo library',
    to: 'https://photos.skydriven.xyz',
  },
  {
    title: 'Proxmox',
    description: 'Virtual machines · Tailscale required away from home',
    to: 'https://192.168.1.41:8006/',
    external: true,
  },
  {
    title: 'Pi-hole',
    description: 'DNS filtering · Tailscale required away from home',
    to: 'http://192.168.1.65/admin/',
    external: true,
  },
]
</script>

<template>
  <main class="flex min-h-dvh items-center justify-center px-6 py-8 sm:px-8">
    <UCard
      class="w-full max-w-[760px] rounded-2xl bg-elevated/90 shadow-2xl"
      :ui="{ body: 'p-6 sm:p-10' }"
    >
      <header>
        <p class="text-xs font-bold tracking-[0.14em] text-primary uppercase">
          SKYSERVER · HOMELAB
        </p>
        <h1
          class="mt-2 text-3xl font-bold tracking-tight text-highlighted sm:text-5xl"
        >
          Welcome to the homelab.
        </h1>
        <p class="mt-3 text-muted">
          Choose a service below. Administrative services require the configured
          access policy.
        </p>
      </header>

      <section
        class="mt-8 grid gap-4 sm:grid-cols-2"
        aria-label="Homelab services"
      >
        <UPageCard
          v-for="service in services"
          :key="service.to"
          v-bind="service"
          :as="{ title: 'h2' }"
          class="bg-default/60 transition-transform motion-safe:hover:-translate-y-0.5 focus-within:ring-2 focus-within:ring-primary"
          :ui="{
            container: 'p-4 sm:p-4',
            title: 'text-base font-semibold',
            description: 'text-sm',
          }"
        />
      </section>

      <p class="mt-4 text-sm text-muted">
        Away from home, connect to Tailscale before opening Proxmox or Pi-hole.
        Both also work on the home network. Proxmox may show a certificate warning
        when opened by its local IP address.
      </p>

      <footer class="mt-8 text-xs text-muted">
        Public web services use the Cloudflare Tunnel. Proxmox and Pi-hole open
        directly on the private network and require their own login.
      </footer>
    </UCard>
  </main>
</template>
