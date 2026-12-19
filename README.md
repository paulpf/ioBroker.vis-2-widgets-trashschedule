# ioBroker.vis-2-widgets-trashschedule

Native VIS 2 widget for displaying the JSON output of `ioBroker.trashschedule`.

Requires vis-2 >= 2.20.0 (React 19).

### **WORK IN PROGRESS**

* (paulpf) Migrated to React 19 and vis-2 2.20.x; rebuilt the widget bundle with the current module-federation setup so the set loads again in vis-2 2.20.

## Usage

1. Install and configure `ioBroker.trashschedule`.
2. Add **ioBroker.vis-2-widgets-trashschedule** in VIS 2.
3. Select a `trashschedule.<instance>.type.json` state as the data source.

The widget supports entry limits, scaling, due-date glow, names, dates, locale and weekday formatting.

## Development

```shell
npm install
npm run build
npm test
```

## License

MIT