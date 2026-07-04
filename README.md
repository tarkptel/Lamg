**Title: How do you get Outlines (constrained JSON generation) to reliably extract 2-3 actions from a single command?**

Running a local Qwen3.5-4B behind Outlines for a voice-controlled smart home (lights/AC/fan control over MQTT). Single-zone, single-action commands work perfectly every time. The moment a sentence covers 2+ rooms with different instructions, extraction gets unreliable.

My schema looks roughly like:

```python
class Action(BaseModel):
    device_type: Literal["light", "ac", "fan"]
    zone_name: Optional[str] = None
    scope: Literal["zone", "global"] = "zone"
    action: Optional[Literal["on", "off"]] = None
    brightness: Optional[int] = None
    color_temp_value: Optional[int] = None
    device_count: Optional[int] = None

class ActionIntent(BaseModel):
    actions: List[Action] = Field(min_length=1)
    response_text: str
```

Example input:

> "turn on lights in software room at 20% brightness and turn on entry zone lights at 100%"

Expected: two `Action` objects, one per zone, each with its own `zone_name`. What I actually get back is inconsistent — sometimes only one `Action` with every field null, sometimes the second clause just disappears from the array, sometimes `zone_name` is left empty and `scope` flips to `global` for no reason, which is worse because then it fans out to every room in the house.

I've beefed up the few-shot examples in the prompt for multi-zone cases and bumped `max_tokens`, and it helps a little but it's still noticeably less reliable than the single-zone case.

My working theory is that this is a constrained-decoding thing — the grammar forces the model to commit token-by-token as it builds the JSON, so there's no room for it to "plan" the array contents before starting to fill in objects, which is exactly what a multi-object list needs. But I don't actually know if that's right or if I'm just prompting badly.

Questions for people who've done more with Outlines:

1. Is there a known pattern in Outlines for reliably generating **variable-length lists of similar structured objects**, or is it just inherently weaker at this than single-object extraction?
2. Has anyone had success just looping — extracting one `Action` per detected zone/clause with N separate single-object calls instead of one multi-object call — versus fighting it as one generation?
3. Is there an Outlines-specific decoding strategy (e.g. different sampler settings, a different generation function/mode) that helps with list-of-structs reliability specifically, or is this purely a "how you structure the calls" problem?
4. For those running small (~4B) local models specifically — does list extraction reliability get meaningfully better on bigger models, or is this a schema-design problem regardless of model size?

Would appreciate any war stories or links to how others have structured multi-item extraction with Outlines (or other constrained-decoding libraries like guidance/lm-format-enforcer) if you've hit the same wall.
