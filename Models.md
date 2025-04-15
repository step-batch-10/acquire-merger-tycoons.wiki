## Hotel Name Type 
```ts
export type HotelName =
  | "Tower"
  | "Sackson"
  | "Worldwide"
  | "Festival"
  | "American"
  | "Imperial"
  | "Continental";
```

## Tile Interface
```ts
export interface Tile {
  label: string;
  isIndependent: boolean;
  isDead: boolean;

  getAdjascentTiles(): void;
}
```
## Hotel Interface
```ts
export interface Hotel {
  id: HotelName;
  isActive: boolean;
  area: number;
  availableShares: number;
  sharePrice: number;
  isSafe: boolean;

  addTile(tile: Tile): void;
  reset(): void;
  mergeWith(hotel: Hotel): void;
  calculateSharePrice(): number;
  updateStocks(): void;
}
```
## Player Interface
```ts
export interface Player {
  id: string;
  name: string;
  tiles: Tile[];
  cash: number;
  shares: Map<HotelName, number>;

  buyShares(hotel: Hotel, amount: number, count: number): void;
  removeTile(tile: Tile): void;
  addTile(tile: Tile): void;

  receiveBonus(amount: number): void;
  sellShare(hotel: Hotel, amount: number, count: number): void;

  getTotalWorth(): number;
}
```
## Game Interface
```ts
export interface Game {
  id: string;
  players: Player[];
  board: Map<string, Tile>;
  hotels: Map<HotelName, Hotel>;
  pile: Tile[];
  currentTurnIndex: number;

  setUpGame(): void;
  placeTile(player: Player, tile: Tile): boolean;
  nextTurn(): void;

  discardDeadTiles(tile: Tile): boolean;
  buildHotel(hotel: Hotel): void;
  mergeHotel(mergerHotel: Hotel, demolishedHotel: Hotel): void;
  
  buyShare(hotel: Hotel, count: number): void;
  
  getActiveHotels(): Hotel[];
  checkEndGame(): boolean;
  tallyScore(): Player[];
}
```

## Room Interface
```ts
export interface Room {
  id: string;
  players: Player[];
  roomLimit: number;
  game: Game;

  addPlayer(player:Player): void;
  startGame(): void;
  isFull(): boolean
}

```