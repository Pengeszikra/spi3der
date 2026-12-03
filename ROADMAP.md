# Roadmap

The full roadmap for the next `.3draft` format and the motion features lives in Spider-Paint: **[ROADMAP.md](https://github.com/Pengeszikra/Spider-Paint/blob/master/ROADMAP.md)**.

## spi3der's part

spi3der uses the 3Draft engine and exposes the same MCP tools as Spider-Paint, in AI chats.

- **Phase 1:** load v2 (JSON Lines) scenes progressively in the widget; keep v1 loading.
- **Phase 2:** scenes assembled from several `.3draft` files and nested frames, loaded from 3draft-models.
- **Phase 3:** MCP tools `animate`, `add_spline`, `sweep`; SVG curve export for checking.
- **Phase 4:** the cinematographer tools `camera_shot`, `camera_move`, `camera_state`, recorded as `shot` records; storyboard export. The agent drives only a camera in directed mode (see `AGENTS.md`).
- **Phase 5:** `add_emitter` with presets.
- **Phase 6:** live sessions as streams whose recording is a story.

No new UI is implied by any of this; UI changes are made only on the owner's request.
