Installing RL_for_ksp packages on Mac with apple silicon, Big Sur

В терминале (в режиме эмуляции rosetta) последовательно:<br>

Install/update Xcode:<br>
`xcode-select --install`<br>

Start terminal under **Rosetta mode**.<br>
Install brew (https://brew.sh) for rosetta emulation mode.

`brew install pyenv`<br>
`brew install pipenv`<br>
<br>
`pyenv install 3.9.6`<br>
`pyenv global 3.9.6`<br>
`pyenv local 3.9.6`<br>
<br>
`brew install swig`<br>
`brew install gcc`<br>
`brew install cmake`<br>
`brew install libomp`<br>
<br>
`export SYSTEM_VERSION_COMPAT=1`<br>
<br>
cd [repo_folder]<br>
`pipenv --rm`<br>
`pipenv shell`<br>
`pipenv install`<br>
`export PYTHONPATH="${PYTHONPATH}:$(pwd)/src"`<br>

------- the end --------

verification code:
```python
import gym
import gym.spaces
import rocket_lander_gym


env = gym.make('RocketLander-v0')
env.reset()

PRINT_DEBUG_MSG = True


while True:
    env.render()
    action = env.action_space.sample()
    observation,reward,done,info =env.step(action)

    if PRINT_DEBUG_MSG:`
        print("Action Taken  ",action)
        print("Observation   ",observation)
        print("Reward Gained ",reward)
        print("Info          ",info,end='\n\n')

    if done:
        print("Simulation done.")
        break
env.close()
```
