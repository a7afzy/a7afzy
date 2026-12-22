[Affan Wakil](https://github.com/a7afzy) / Engineering design

# Specifying a traffic-light system for a busy crossing

What should happen if an ambulance approaches while someone is still crossing the road?

I led the research and specification work for a university team project on a proposed traffic-light system. We looked at how existing Puffin crossings work and considered what information a junction would need to respond to pedestrians, cyclists and emergency vehicles.

## How we turned user needs into requirements

| Situation | Proposed requirement | What I’d check |
| --- | --- | --- |
| A pedestrian needs more time to cross | Use crossing occupancy to determine whether to extend the crossing time. | Would someone walking slowly remain detectable throughout the crossing? |
| An emergency vehicle approaches | Consider a priority request while protecting pedestrians already crossing. | How long does the emergency vehicle wait, and was anyone still crossing when priority was granted? |
| A cyclist approaches the junction | Include cyclists in the detection requirements. | How often does the system miss a cyclist waiting at the junction? |

## How I’d evaluate the proposal

I’d compare pedestrian waiting time, vehicle delay and emergency vehicle delay against the existing crossing under the same traffic conditions. I’d report those separately, because a shorter wait for drivers could hide a longer wait for pedestrians.

Our deliverable was a design specification. These are proposed checks for a future simulation.

[Back to my projects](https://github.com/a7afzy#selected-projects)
