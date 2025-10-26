<template>
    <nav class="flex items-center justify-between paddings py-6 border-b-2 border-own-border">
        <div class="w-[80px]">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6628074b71d6e1e95593d310_Logo.svg" alt="imglogo">
        </div>
        <div class="flex items-center gap-6">
            <ul class="lg:flex hidden items-center gap-6">
                <li><a href="#">Process</a></li>
                <li><a href="#">Integrations</a></li>
                <li><a href="#">Pricing</a></li>
                <li><a href="#">FAQ</a></li>
                <li><a href="#">Reviews</a></li>
            </ul>
            <button class="btns lg:flex hidden">Buy Template</button>
            <svg xmlns="http://www.w3.org/2000/svg" class="lg:hidden block" width="38" height="38" viewBox="0 0 24 24"><!-- Icon from Meteor Icons by zkreations - https://github.com/zkreations/icons/blob/main/LICENSE --><path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 6h14M7 12h14M7 18h14M3 18"/></svg>
        </div>
    </nav>

<!--    landing page template-->
    <section class="flex paddings md:gap-0 gap-8 md:flex-row flex-col lg:items-end items-start pb-20 mt-18 herobgimgs bg-no-repeat md:bg-[url(https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/665b169cd354209f30160ac5_Square-Shapes.svg)]">
        <div class="md:w-[50%] w-full">
            <div class="xl:w-[70%] w-full flex flex-col gap-4">
                <h1 class="lg:text-6xl text-5xl leading-[1.1] font-bold">Landing Page Template for <span class="text-own-primary">Startups</span></h1>
                <p>Use our template to quickly and efficiently brand your growing business.</p>
                <div class="flex md:flex-row flex-col items-center flex-grow gap-3">
                    <button class="btns !px-8 md:basis-auto w-full md:w-auto shrink-0 !py-4">Preview Template</button>
                    <button class="outline-btns !px-8 md:basis-auto w-full md:w-auto shrink-0 !py-4">Learn More</button>
                </div>
            </div>
        </div>

        <div class="md:w-[50%] w-full">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/662a5c31b674b313da821db0_Hero-Illustration.svg" alt="img" />
        </div>
    </section>

<!--    company using template-->
    <section class="paddings">
        <h1 class="text-xl lg:text-center text-left font-semibold">More than <span class="text-own-primary">1000+</span> Companies using our template</h1>
        <div class="grid md:grid-cols-6 grid-cols-2 gap-10 justify-items-center items-center mt-6">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665ab9ed663c4f53ebba1e8_DotSquare-Logo.svg" alt="dotsquare">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665abbcfc4dca184183e738_Wiggle-Logo.svg" alt="wiggle">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665abe3bb1cc3289b9bfd5a_Sealife-Logo.svg" alt="sealife">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665ac001434b3a48f948b84_LoopMedia-Logo.svg" alt="loopmedia">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665ac172b9167ca66cce90e_Tricole45-Logo.svg" alt="tricole45">
            <img src="https://cdn.prod.website-files.com/6627e9a3eba2a9009dbdeffe/6665ac32bb1cc3289b9c29a4_PlutoDelux-Logo.svg" alt="plutodelux"></img>
        </div>
    </section>

<!--    custom components-->
    <section class="paddings mt-[150px]">
        <h1 class="section-headings">Including Custom-made Illustrations</h1>
        <p class="xl:w-[40%] lg:w-[60%] md:w-[70%] w-full mt-2">Our unique illustrations will allow you to explain concepts relevant to SaaS industry in an engaging and fun way.</p>
        <div class="grid md:grid-cols-3 grid-cols-1 gap-5 mt-10">
            <div class="cards flex flex-col gap-3 border-[3px] border-own-border rounded-2xl p-8 hover:border-own-primary transition-all">
                <svg xmlns="http://www.w3.org/2000/svg" width="42" height="42" viewBox="0 0 24 24"><!-- Icon from Material Symbols by Google - https://github.com/google/material-design-icons/blob/master/LICENSE --><path fill="currentColor" d="M5 4v6.025V10v10zv5zM3 22V2h10l6 6v2.5q-.475-.2-.975-.312T17 10.025V9h-5V4H5v16h6.025q.4.6.9 1.113t1.1.887zm13.5-3q1.05 0 1.775-.725T19 16.5t-.725-1.775T16.5 14t-1.775.725T14 16.5t.725 1.775T16.5 19m5.1 4l-2.7-2.7q-.525.35-1.137.525T16.5 21q-1.875 0-3.187-1.312T12 16.5t1.313-3.187T16.5 12t3.188 1.313T21 16.5q0 .65-.175 1.263T20.3 18.9l2.7 2.7z"/></svg>
                <p class="text-2xl font-bold">Easy Setup</p>
                <p>Get going in days not months with our template.</p>
            </div>
            <div class="cards flex flex-col gap-3 border-[3px] border-own-border rounded-2xl p-8 hover:border-own-primary transition-all">
                <svg xmlns="http://www.w3.org/2000/svg" width="42" height="42" viewBox="0 0 24 24"><!-- Icon from Solar by 480 Design - https://creativecommons.org/licenses/by/4.0/ --><g fill="none" stroke="currentColor" stroke-linecap="round" stroke-width="1.5"><path d="M12 6v12m3-8.5C15 8.12 13.657 7 12 7S9 8.12 9 9.5s1.343 2.5 3 2.5s3 1.12 3 2.5s-1.343 2.5-3 2.5s-3-1.12-3-2.5"/><path d="M7 3.338A9.95 9.95 0 0 1 12 2c5.523 0 10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12c0-1.821.487-3.53 1.338-5"/></g></svg>                <p class="text-2xl font-bold">Flexible Pricing</p>
                <p>Find the right pricing plan for your custom needs.</p>
            </div>
            <div class="cards flex flex-col gap-3 border-[3px] border-own-border rounded-2xl p-8 hover:border-own-primary transition-all">
                <svg xmlns="http://www.w3.org/2000/svg" width="42" height="42" viewBox="0 0 24 24"><!-- Icon from Material Symbols by Google - https://github.com/google/material-design-icons/blob/master/LICENSE --><path fill="currentColor" d="M10 16h4q.425 0 .713-.288T15 15v-3q0-.425-.288-.712T14 11v-1q0-.825-.587-1.412T12 8t-1.412.588T10 10v1q-.425 0-.712.288T9 12v3q0 .425.288.713T10 16m1-5v-1q0-.425.288-.712T12 9t.713.288T13 10v1zm1 10.9q-.175 0-.325-.025t-.3-.075Q8 20.675 6 17.637T4 11.1V6.375q0-.625.363-1.125t.937-.725l6-2.25q.35-.125.7-.125t.7.125l6 2.25q.575.225.938.725T20 6.375V11.1q0 3.5-2 6.538T12.625 21.8q-.15.05-.3.075T12 21.9m0-2q2.6-.825 4.3-3.3t1.7-5.5V6.375l-6-2.25l-6 2.25V11.1q0 3.025 1.7 5.5t4.3 3.3m0-7.9"/></svg>                <p class="text-2xl font-bold">Secure Solution</p>
                <p>Highest security standards will provide a peace of mind.</p>
            </div>
        </div>
    </section>
</template>

<style scoped></style>
<script setup lang="ts">
</script>