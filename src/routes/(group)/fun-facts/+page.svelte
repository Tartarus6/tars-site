<script lang="ts">
	import ButtonComponent from '$lib/ButtonComponent.svelte';
	import TerminalComponent from '$lib/TerminalComponent.svelte';
	import katex from 'katex';
</script>

<div class="flex w-full place-content-center">
	<div class="flex w-full flex-col place-items-center gap-8 lg:w-[80%]">
		<ButtonComponent class="mb-8">
			<h3 class="p-2">Fun Facts!</h3>
		</ButtonComponent>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Air Conditioning">
				<p>Did you know that traditional air conditioning systems have an effieicncy above 100%?</p>
				<p>
					Air conditioning loops don't "create" cold, they just make one thing colder by making
					another thing hotter
				</p>
				<p>
					Since they are essentially just moving heat around, they can move more energy than what
					you put in.
				</p>
				<p>A typical air conditioner has a "Coefficient of Performance" of between 350% and 500%</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Zippers">
				<p>
					Did you know that the teeth on plastic zippers are usually made of a single coil of
					plastic?
				</p>
				<p>
					If you follow it, you'll see that it coils like a screw, rather than being made up of
					separate teeth
				</p>
				<p>
					That does explain why modern cheap zippers really suck, the plastic can easily slip, or
					get bent.
				</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Super Glue">
				<p>Did you know that super glue reacts with water?</p>
				<p>
					Water greatly accelerates the curing process, which is why it instantly sticks to fingers
				</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Cosmic Coincedence">
				<p>
					Did you know that, from the earth's surface, the sun and the moon appear almost the exact
					same size?
				</p>
				<p>That's why solar eclipses look the way they do, since the moon likes up so perfectly</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Soap">
				<p>Did you know that soap itsself doesn't really clean anything?</p>
				<p>Soap just makes it so that oil and water can mix (usually they can't mix).</p>
				<p>Soap does this by lowering the surface tension of water that it's dissolved in.</p>
				<p>This property means soap is a "surfactant"</p>
				<p>Soap's only real purpose is to make water more effective at washing grime away</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Largest Animal">
				<p>
					Did you know that the blue whale is not only the largest animal species alive, it's also
					the largest animal species to ever exist?
				</p>
				<p>The heaviest weighed blue whale was 190 tonnes and 27.6 meters long</p>
				<p>We have never seen evidence of a larger animal.</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Diamonds">
				<p>Did you know that diamonds aren't actually that strong?</p>
				<p>Pure diamonds can, pretty easily, be broken into pieces using a normal hammer.</p>
				<p>While diamonds are extremely hard, they are also very brittle.</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Reversing Sound">
				<p>Did you know that if you flip the wires going into a speaker, it will sound the same?</p>
				<p>
					Speakers are just little magnets to push a disc around, so flipping the wires (usually)
					just means that when it would've been pushed out before it's now pushed in, and vice
					versa.
				</p>
				<p>
					Since we hear sound as the almplitude and frequency of air pressure changes, the only
					thing that matters is the gaps between the speaker being pushed out and it being pushed
					in.
				</p>
				<p>So flipping them makes no difference.</p>
			</TerminalComponent>
		</div>
		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="Electricity Backwards">
				<p>
					Did you know that a lot of electrical components can also do the opposite of their usual
					purpose?
				</p>
				<p>A speaker is also a microphone, a microphone is a speaker.</p>
				<p>A generator is a motor, and a motor is a generator.</p>
				<p></p>
				<p>
					For motors/generators: they are essentially the same thing. If you give them power they'll
					spin.
				</p>
				<p>
					But if you spin them without giving them power, they will resist the movement and generate
					power.
				</p>
				<p></p>
				<p>
					One of the craziest examples is LEDs. Normally you power them, and they generate light.
				</p>
				<p>But if you hit them with a ton of light, they will generate power.</p>
				<p></p>
				<p>
					There's obviously a reason that generator's look different than motors, and that solar
					panels aren't made of LEDs.
				</p>
				<p>
					It's because things usually aren't very good at doing their opposite-job. It's just
					interesting that it works.
				</p>
			</TerminalComponent>
		</div>

		<div
			class="bg-tarblue-900/30 border-tarblue-700 grid w-full grid-cols-1 gap-4 rounded-xl border-2 p-4 lg:grid-cols-[auto_1fr]"
		>
			<ButtonComponent class="mx-auto lg:mx-0">
				<span>hi :)</span>
			</ButtonComponent>
			<TerminalComponent title="">
				<p></p>
			</TerminalComponent>
		</div>
	</div>
</div>
