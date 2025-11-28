<script>
  import { gsap } from "gsap";
  import { onMount } from "svelte";

  let dark = false;
  let backgroundEl;
  let sunEl;
  let moonEl;

  function toggleDark() {
    dark = !dark;


    gsap.fromTo(
      backgroundEl,
      { opacity: 0.5, scale: 0.98 },
      { opacity: 1, scale: 1, duration: 0.3, ease: "power2.out" }
    );


    if (dark) {

      gsap.to(sunEl, { opacity: 0, duration: 0.3 });
      gsap.fromTo(moonEl, { opacity: 0, rotate: -40 }, { opacity: 1, rotate: 0, duration: 0.5, ease: "back.out(2)" });
    } else {

      gsap.to(moonEl, { opacity: 0, duration: 0.3 });
      gsap.fromTo(sunEl, { opacity: 0, rotate: 40 }, { opacity: 1, rotate: 0, duration: 0.5, ease: "back.out(2)" });
    }
  }
</script>


<main
  bind:this={backgroundEl}
  id="background"
  class="min-h-screen flex flex-col items-center justify-center transition-colors duration-300"
  class:bg-white={!dark}
  class:bg-neutral-900={dark}
>
<div class="flex items-center justify-center space-x-4">
  <img bind:this={moonEl} id="moon" class="w-20 opacity-0" src="../../../img/download.jpg" alt="Moon" />
  <img bind:this={sunEl} id="sun" class="w-20 opacity-100" src="../../../img/download.png" alt="Sun" />
</div>


  <button
    id="darkmode"
    on:click={toggleDark}
    class="mt-4 px-4 py-2 bg-yellow-400 text-black rounded font-semibold"
  >
    Sun and Moon!
  </button>

</main>
