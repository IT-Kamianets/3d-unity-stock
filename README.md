# 3d-unity-stock

The goods of a business: what lies on the shelf, what it cost, when it goes bad, and what is on its way.

### Install

In Unity open Window > Package Manager > + > Add package from git URL and enter the URL with the version tag:

```text
https://github.com/IT-Kamianets/3d-unity-stock.git#v<version>
```

or add it to `Packages/manifest.json` of the game (pin a tag, never a branch):

```json
{
  "dependencies": {
    "com.itkamianets.3d-unity-stock": "https://github.com/IT-Kamianets/3d-unity-stock.git#v0.1.0"
  }
}
```

The versions are listed on the [releases page](https://github.com/IT-Kamianets/3d-unity-stock/releases) with their changelog. Unity needs 6000.7 or newer.

### Logic

- `Shelf`: one kind of goods in batches. The batch that goes bad first is used first. `Take` and `Expire` tell what the goods were worth.
- `Supplier`: price, delivery time, smallest order, and how often a delivery is late or too small.
- `Delivery`: an open order with its lines. `Judge` decides from a number between 0 and 1 whether it comes on time, late or short.

There is no clock and no random generator inside: the game gives the time and the numbers, so time away can equal time watched.

### Status

Used by Coffee Shop Business Simulator.
