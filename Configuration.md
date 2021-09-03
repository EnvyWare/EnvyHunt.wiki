Example Config:

```yaml
config-interface:
    title: PixelHunt
    height: 3
    fill-type: BLOCK
    filler-items:
        one:
            type: minecraft:stained_glass_pane
            amount: 1
            damage: 14
            name: ' '
            lore: []
spawn-broadcast: []
timeout-broadcast: []
hunts:
    Simple:
        gui:
            X: 1
            Y: 1
        random-reward-commands: false
        reward-commands:
        - broadcast Testing %player%
        require-species: true
        allow-legends: false
        allow-ultra-beasts: false
        allow-evolutions: true
        require-gender: false
        require-growth: false
        numer-of-possible-growths: 2
        require-nature: false
        number-of-possible-natures: 2
        require-iv-percentage: false
        random-iv-generation: true
        minimum-iv-percentage: 30
        maximum-iv-percentage: 100
        max-ivs: false
        iv-multiplier-enabled: false
        iv-multiplier: 1.5
        max-duration-minutes: 30

```