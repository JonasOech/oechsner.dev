<script lang="ts">
	// Head-to-head match-ups from the notebook's `battles` export: one small dot plot per
	// group, each item's up ratio as a dot with its 95 % Wilson interval as a bar, and the
	// baseline as a dashed rule. With ~30 votes per item the interval is about ± 17 points,
	// so overlapping bars read as a tie without a sentence about it. Use it in a post as
	//
	//   <Battles path="ranking-everything-battles.csv" groups={['Pizza', 'OS']} />
	//
	// The CSV has columns battle, item_id, up, down, ratio and is read at build time like
	// DataFrame's. It renders plain HTML with the percentage as text, so feed readers get a
	// readable list (see feed-content.ts).
	import { onMount } from 'svelte';
	import { parseCsv } from '$lib/csv';

	const files = import.meta.glob<string>('/src/lib/data/*.csv', {
		query: '?raw',
		import: 'default',
		eager: true
	});

	let {
		path,
		groups,
		groupLabels = {},
		itemLabels = {},
		baseline,
		caption
	}: {
		/** A CSV in src/lib/data. */
		path: string;
		/** Which battles to show, in this order. Defaults to every battle with 2+ items. */
		groups?: string[];
		/** Display names for battles. */
		groupLabels?: Record<string, string>;
		/** Display names for item ids; others are prettified ('gta-5' → 'Gta 5'). */
		itemLabels?: Record<string, string>;
		/** Up ratio drawn as a reference rule, 0–1. */
		baseline?: number;
		caption?: string;
	} = $props();

	type Item = { id: string; up: number; n: number; ratio: number; lo: number; hi: number };

	// 95 % Wilson score interval, as in the app's leaderboard.
	function wilson(up: number, n: number): [number, number] {
		if (n === 0) return [0, 1];
		const z = 1.96;
		const p = up / n;
		const d = 1 + (z * z) / n;
		const c = (p + (z * z) / (2 * n)) / d;
		const h = (z * Math.sqrt((p * (1 - p)) / n + (z * z) / (4 * n * n))) / d;
		return [Math.max(0, c - h), Math.min(1, c + h)];
	}

	let battles = $derived.by(() => {
		const name = path.split('/').pop() ?? path;
		const csv = files[`/src/lib/data/${name}`];
		if (csv === undefined) throw new Error(`Battles: no CSV at src/lib/data/${name}`);

		const [header, ...body] = parseCsv(csv);
		const col = (c: string) => {
			const i = header.findIndex((h) => h.trim() === c);
			if (i < 0) throw new Error(`Battles: ${name} has no "${c}" column`);
			return i;
		};
		const [b, id, up, down] = ['battle', 'item_id', 'up', 'down'].map(col);

		const byGroup = new Map<string, Item[]>();
		for (const r of body) {
			const u = Number(r[up]);
			const n = u + Number(r[down]);
			const [lo, hi] = wilson(u, n);
			const g = r[b].trim();
			if (!byGroup.has(g)) byGroup.set(g, []);
			byGroup.get(g)!.push({ id: r[id].trim(), up: u, n, ratio: n ? u / n : 0, lo, hi });
		}

		const order = groups ?? [...byGroup.keys()].filter((g) => byGroup.get(g)!.length > 1);
		return order.map((g) => {
			const items = byGroup.get(g);
			if (!items) throw new Error(`Battles: no battle "${g}" in ${name}`);
			return { name: g, items: [...items].sort((x, y) => y.ratio - x.ratio) };
		});
	});

	const pretty = (id: string) =>
		itemLabels[id] ?? id.replace(/-/g, ' ').replace(/^./, (c) => c.toUpperCase());
	const pct = (v: number) => `${Math.round(v * 100)}%`;
	const pos = (v: number) => `${v * 100}%`;

	// A menu of every battle and one panel showing the open one. Until hydration every
	// battle renders, so no-JS and feed readers see them all.
	let mounted = $state(false);
	onMount(() => (mounted = true));
	let open = $state(0);
	const uid = $props.id();

	// Arrow keys move along the menu, as in any tab list.
	function onkey(e: KeyboardEvent) {
		const step = { ArrowRight: 1, ArrowDown: 1, ArrowLeft: -1, ArrowUp: -1 }[e.key];
		const jump = e.key === 'Home' ? 0 : e.key === 'End' ? battles.length - 1 : undefined;
		if (step === undefined && jump === undefined) return;
		e.preventDefault();
		open = jump ?? (open + step! + battles.length) % battles.length;
		document.getElementById(`${uid}-tab-${open}`)?.focus();
	}

	// One selected item per battle, keyed by battle name; clicking it again clears it.
	let selected = $state<Record<string, string | undefined>>({});
	const toggle = (battle: string, id: string) =>
		(selected[battle] = selected[battle] === id ? undefined : id);

	function verdict(item: Item): string {
		if (baseline === undefined) return '';
		if (item.lo > baseline) return ' · clearly above the baseline';
		if (item.hi < baseline) return ' · clearly below the baseline';
		return ' · not distinguishable from the baseline';
	}
</script>

<figure class="battles" style:--baseline={baseline === undefined ? undefined : pos(baseline)}>
	{#if mounted}
		<div class="menu" role="tablist" aria-label="Match-ups" tabindex="-1" onkeydown={onkey}>
			{#each battles as battle, i (battle.name)}
				<button
					type="button"
					role="tab"
					class="tab"
					id="{uid}-tab-{i}"
					aria-selected={open === i}
					aria-controls="{uid}-panel-{i}"
					tabindex={open === i ? 0 : -1}
					onclick={() => (open = i)}
				>
					{groupLabels[battle.name] ?? battle.name.replace(/_/g, ' ')}
				</button>
			{/each}
		</div>
	{/if}
	<div class="grid" class:single={mounted}>
		{#each battles as battle, i (battle.name)}
			{@const pick = battle.items.find((it) => it.id === selected[battle.name])}
			<section
				hidden={mounted && open !== i}
				role={mounted ? 'tabpanel' : undefined}
				id="{uid}-panel-{i}"
				aria-labelledby={mounted ? `${uid}-tab-${i}` : undefined}
			>
				<h4 class:sr-only={mounted}>{groupLabels[battle.name] ?? battle.name.replace(/_/g, ' ')}</h4>
				<ul>
					{#each battle.items as item (item.id)}
						<li>
							<button
								type="button"
								class="row"
								class:active={pick?.id === item.id}
								class:dim={pick && pick.id !== item.id}
								aria-pressed={pick?.id === item.id}
								title="{item.up} of {item.n} up · 95% interval {pct(item.lo)}–{pct(item.hi)}"
								onclick={() => toggle(battle.name, item.id)}
							>
								<span class="name">{pretty(item.id)}</span>
								<span class="track" aria-hidden="true">
									{#if baseline !== undefined}<span class="base"></span>{/if}
									<span class="ci" style:left={pos(item.lo)} style:right={pos(1 - item.hi)}></span>
									<span class="dot" style:left={pos(item.ratio)}></span>
								</span>
								<span class="value">{pct(item.ratio)}</span>
							</button>
						</li>
					{/each}
				</ul>
				{#if pick}
					<p class="detail">
						{pretty(pick.id)}: {pick.up} up, {pick.n - pick.up} down · 95% {pct(pick.lo)}–{pct(
							pick.hi
						)}{verdict(pick)}
					</p>
				{/if}
			</section>
		{/each}
	</div>
	{#if caption}
		<figcaption>{caption}</figcaption>
	{/if}
</figure>

<style>
	.battles {
		margin-block: var(--s-6);
	}

	.grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(min(100%, 13.5rem), 1fr));
		gap: var(--s-4) var(--s-5);
		padding-block: var(--s-4);
		border-block: 1px solid var(--line);
	}

	h4 {
		margin: 0 0 var(--s-1);
		font-size: 0.75rem;
		font-weight: 600;
		color: var(--text);
	}

	ul {
		list-style: none;
		margin: 0;
		padding: 0;
	}

	li {
		margin: 0;
	}

	.row {
		width: 100%;
		border: 0;
		border-radius: 3px;
		background: none;
		font: inherit;
		text-align: left;
		cursor: pointer;
		transition: opacity 180ms var(--ease-out), background-color 180ms var(--ease-out);
		display: grid;
		grid-template-columns: 5.75rem 1fr 2.25rem;
		align-items: center;
		gap: var(--s-2);
		padding: 0 var(--s-1);
		margin: 0;
		font-size: 0.75rem;
		line-height: 1.35;
	}

	@media (hover: hover) and (pointer: fine) {
		.row:hover {
			background: var(--surface);
		}
	}

	.row:focus-visible {
		outline: none;
		box-shadow: var(--focus-ring);
	}

	.row.dim {
		opacity: 0.45;
	}

	.row.active .name,
	.row.active .value {
		color: var(--text);
	}

	.detail {
		margin: var(--s-1) 0 0;
		font-size: 0.75rem;
		line-height: 1.35;
		color: var(--text-muted);
	}

	/* Text tabs over a hairline. The open one is --text with an accent rule that wipes in
	   from the left (DESIGN.md §7: underlines via scaleX, never text-decoration). The menu's
	   own hairline doubles as the grid's top border, so .grid drops that edge below. */
	.menu {
		display: flex;
		flex-wrap: wrap;
		gap: 0 var(--s-5);
		border-bottom: 1px solid var(--line);
	}

	.tab {
		position: relative;
		border: 0;
		background: none;
		margin: 0;
		padding: var(--s-2) 0;
		font: inherit;
		font-size: 0.8125rem;
		font-weight: 600;
		line-height: 1.35;
		color: var(--text-secondary);
		cursor: pointer;
		transition: color var(--dur-fast) var(--ease-out);
	}

	.tab::after {
		content: '';
		position: absolute;
		inset-inline: 0;
		bottom: -1px;
		height: 2px;
		background: var(--accent);
		transform: scaleX(0);
		transform-origin: left;
		transition: transform 280ms var(--ease-out);
	}

	@media (hover: hover) and (pointer: fine) {
		.tab:hover {
			color: var(--text);
		}
	}

	.tab:active {
		color: var(--text);
	}

	.tab:focus-visible {
		outline: none;
		border-radius: 3px;
		box-shadow: var(--focus-ring);
	}

	.tab[aria-selected='true'] {
		color: var(--text);
	}

	.tab[aria-selected='true']::after {
		transform: scaleX(1);
	}

	@media (pointer: coarse) {
		.tab {
			display: inline-flex;
			align-items: center;
			min-height: 44px;
		}
	}

	.grid.single {
		grid-template-columns: 1fr;
		border-top: 0;
	}

	.grid.single .row {
		font-size: 0.8125rem;
		grid-template-columns: 9rem 1fr 2.75rem;
		padding-block: 0.15rem;
	}

	.sr-only {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip-path: inset(50%);
		white-space: nowrap;
	}

	.name {
		color: var(--text-secondary);
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.value {
		text-align: right;
		font-variant-numeric: tabular-nums;
		color: var(--text-secondary);
	}

	.track {
		position: relative;
		height: 0.75rem;
		background: linear-gradient(var(--line), var(--line)) center / 100% 1px no-repeat;
	}

	.base {
		position: absolute;
		inset-block: -0.2rem;
		left: var(--baseline);
		border-left: 1px dashed var(--text-muted);
	}

	.ci {
		position: absolute;
		top: 50%;
		height: 0.25rem;
		transform: translateY(-50%);
		border-radius: 999px;
		background: rgba(var(--series-cool-rgb), 0.35);
	}

	.dot {
		position: absolute;
		top: 50%;
		width: 0.5rem;
		height: 0.5rem;
		transform: translate(-50%, -50%);
		border-radius: 50%;
		background: var(--series-cool);
	}
</style>
