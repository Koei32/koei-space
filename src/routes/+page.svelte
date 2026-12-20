<script lang="ts">
    import Footer from "$lib/components/footer.svelte";
    import Navbar from "$lib/components/navbar.svelte";
    import { titles } from "$lib/titles";
    let title = titles[Math.floor(Math.random() * titles.length)];
</script>

<svelte:head>
    <title>koei.space - {title}</title>
</svelte:head>

<div class="wrapper">
    <Navbar />
    <Footer />
</div>
<!--  -->
<p style="color: white">hi exstacy colon three</p>
<img src="bean.png" alt="bean" />
<p style="color: magenta">hi bean</p>
<p style="color: turquoise">hi akhriman</p>
<img
    src="koeispace.gif"
    alt="koei.space 88x31"
    title="epic 88x31 courtesy of deko"
/>

<style>
    .wrapper {
        height: 100vh;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
    }
</style>
