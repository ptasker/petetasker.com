petetasker.com Astro site

## Blog images

Save images in `public/assets/` and reference them from post frontmatter without the `public` prefix:

```yaml
headerImage: /assets/dns-talk/architecture.png
headerImageAlt: 'The PowerDNS writer and three sites start with the same database version.'
thumbnail: /assets/dns-talk/social.png
thumbnailAlt: 'How DNS Zones Get Around the World by Peter Tasker.'
```

All fields are optional. `headerImage` appears below the post metadata. Social cards and structured data use `thumbnail` (ideally 1200 x 630), then `headerImage`, then the site default.

Each level starts with a ghost wave and ends with a randomly selected boss encounter, including Garaka. Defeat the boss to advance to the next level. Boss selection is independent each level, so repeats are possible; pausing or retrying an escaped boss keeps the same selection.

## Boss Testing

Run `npm run dev`, open `/#ghost-patrol`, and focus the game canvas. The development-only shortcuts start a fresh encounter:

- `1`: Stay Puft
- `2`: Terror Dog
- `3`: The Scoleri Brothers (both together)
- `4`: Slime Serpent
- `5`: Garaka

Press the same key to restart a fight, or another key to switch bosses. Each shortcut starts the selected boss at level 1 difficulty. Boss test runs do not save personal bests or leaderboard entries. After a test run ends, Play again starts a normal game. Shortcuts are disabled in production builds.

Run `npm test` for the boss encounter and frame-by-frame trap alignment checks at narrow and wide stage widths, with normal and reduced motion.
