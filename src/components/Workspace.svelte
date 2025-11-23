<script>
import Panel from "./Panel.svelte";
import PingPong from "./PingPong.svelte";

let ping = true;
let backgroundColor = "rgb(209, 211, 34)"
let backgroundColorTwo = "rgb(76, 230, 254)"

function updatePingPongPanels(){
  ping = !ping
  backgroundColor = updateBackgroundColor()
  backgroundColorTwo = updateBackgroundColor()
}

function updateBackgroundColor(){
  const r = Math.floor(Math.random() * 256);
  const g = Math.floor(Math.random() * 256);
  const b = Math.floor(Math.random() * 256);

  return `rgb(${r}, ${g}, ${b})`;
}
</script>

<div class="workspace">
  <div class="row">
    <Panel backgroundColor={backgroundColor}>
      <PingPong isPing={ping} on:ping-pong={updatePingPongPanels}/>
    </Panel>
    <Panel backgroundColor={backgroundColorTwo}>
      <PingPong isPing={!ping} name="Pong" on:ping-pong={updatePingPongPanels}/>
    </Panel>
    <Panel useBackgroundInput />
  </div>
</div>

<style scoped>
.workspace {
  align-items: center;
  border: 2px dashed black;
  display: flex;
  justify-content: center;
  min-height: 200px;
  width: 400px;
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin: 0.5rem;
}
</style>
