<script setup>
import Background from './components/Background.vue'
import debugVar from './components/debugVar.vue'
import LinkButton from './components/LinkButton.vue'
import TextBox from './components/TextBox.vue'
import ProfilePicture from './components/ProfilePicture.vue'

import { links_list, personal_phrases, username } from './scripts/settings'


</script>


<template>
	<debugVar class="fixed" />

	<!-- main content -->
	<section id="content" class="relative z-10 min-h-screen pb-14 px-4 flex flex-col justify-center items-center font-[Wondermail]">

		<!-- Header -->
		<div class="my-6 flex flex-col justify-center items-center gap-4">
			<ProfilePicture />
			<TextBox :phrases="personal_phrases" :username="username" sleepTime=50 />
		</div>

		<!-- Links -->
		<div class="flex flex-col items-center gap-2.5">
			<template v-for="(item, index) in links_list" :key="item.title">
				<LinkButton :link_obj="links_list[index]" />
			</template>
		</div>
	</section>

	<!-- paralaxed background -->
	<div id="bg-wrapper" class="overflow-hidden w-screen h-screen fixed top-0 left-0 bg-[#0b0d12] pointer-events-none">
		<Background />
	</div>
</template>


<style>
@font-face {
	font-family: "WonderMail";
	src: url("/assets/fonts/wondermail.ttf") format("truetype");
	font-weight: normal;
	font-style: normal;
	font-display: swap;
}

#id {
	font-family: "WonderMail";
}

html, body {
	margin: 0;
	padding: 0;
	background-color: #0b0d12;
	overflow-x: hidden;
}

#bg-wrapper {
	background-color: #0b0d12;
}
</style>
