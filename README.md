<div align="center">

# bxnde-dmvcreator

**Driving and flight schools with theory and practical exams, route editor and an examiner who talks.**

![version](https://img.shields.io/badge/version-0.3.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-HU%20%2F%20EN-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Driving and flight schools for FiveM: theory and practical exams, realistic routes, licences and an examiner who talks. There is no config file: schools, questions, routes and props are all made in game on the `/dmvconfig` panel.

## Features

- **Ready to use**: a driving school (motorcycle, car, truck) and a flight school (helicopter, plane) with questions, routes, course props and examiner lines
- **Theory exam**: questions with pictures, random order, time limit; the server checks the answers, the client never gets the right ones
- **Practical exam** built from 21 kinds of tasks: engine, lights, turn signal, parking (also in reverse), full stop, crosswalk with a pedestrian, slalom, free driving, take-off, hover, landing, engine failure, vehicle inspection, refuelling and more
- **Realistic driving**: speeding, collisions, missing turn signal, hit cones and missed stops cost error points; leaving the vehicle or the route ends the exam
- **Route recorder**: drive along and drop the points, then test the exam from any task
- **Prop editor**: place cones, barriers, signs and decoration in the world (370 props with bxnde-dmvcreator-props, or any model name)
- **Examiner voice (ElevenLabs)**: every line can be made as speech from the panel. Lines are stored in the database, so each one uses your quota once. Subtitles always work, also without a key
- **Licences** through bxnde-bridge, chosen from the list of your licence script, and an entry in the licence list of the framework for police tablets. When the police take it away, the exam must be done again
- **Results**: search, take back or grant exams, statistics of the week
- **Rules**: wait time after a failed exam, theory validity, required exams, time limit, tolerance, penalties
- **Permission per action**: settings, schools and exams, voice, results
- **Several Discord webhooks**, each with its own name, colour and categories
- **Server side security**: session token on every request, rate limit, payload, timing and position checks
- 6 layouts, accent colours and a custom logo
- Languages: Hungarian, English

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.29.0 or newer (and bxnde-interface 0.7.0 for the 3D texts)
- A framework: QBCore, Qbox, ESX or qs-core
- OneSync
- Optional: bxnde-dmvcreator-props (full prop list), an ElevenLabs account (voice)

## Installation

1. Put the folder in your resources, for example `resources/[bxnde]/bxnde-dmvcreator`. Keep the folder name.
2. `server.cfg`, after the framework and the licence script:
   ```cfg
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-dmvcreator-props
   ensure bxnde-dmvcreator
   ```
3. Open `/dmvconfig` in game and choose the licence of every exam.
4. Voice (optional): save your ElevenLabs key on the Voice page, then make the missing lines. The key can also come from `server.cfg`: `set bxnde_dmvcreator_elevenlabs "..."`. Players never get the key.

The tables are created by the script: `bxnde_dmvcreator_settings`, `bxnde_dmvcreator_schools`, `bxnde_dmvcreator_categories`, `bxnde_dmvcreator_results`, `bxnde_dmvcreator_voices`, `bxnde_dmvcreator_secrets`.

## Commands

| Command | What it does |
|---|---|
| `/dmvconfig` | Settings, schools, exams |
| `/dmvquit` | Give up the running practical exam |
| `bxnde-dmvcreator:resetperms` | Server console: resets the permissions |

Both chat commands can be renamed in the panel. The `bxnde-dmvcreator.admin` ACE always allows everything.

## Server exports

`target` is a server id or an identifier.

```lua
local dmv = exports['bxnde-dmvcreator']

dmv:GetPassed(target)              -- table<string, integer>: exam id = time of the pass
dmv:HasPassed(target, 'B')         -- boolean: practical exam passed
dmv:HasTheory(target, 'B')         -- boolean: the theory exam is valid now
dmv:Revoke(target, 'B')            -- boolean: takes back the exam (and the licence of an online player)
dmv:Grant(src, 'B')                -- boolean: marks the exam as passed and gives the licence
dmv:GetActiveExam(src)             -- { category, step, errors, started, test } | nil
dmv:CancelExam(src, reason)        -- ends the running practical exam as failed
dmv:GenerateVoices(schoolId, category) -- makes the missing examiner lines (both optional, uses your quota)
dmv:GetVoiceStatus(schoolId, category) -- { lines, ready, chars, missing, job }
dmv:GetContent()                   -- schools, categories (copies)
dmv:GetSettings()                  -- settings (copy)
```

## Client exports

```lua
local dmv = exports['bxnde-dmvcreator']

dmv:OpenSchool('drive')            -- opens the window (the player must be near the school)
dmv:IsInExam()                     -- boolean
dmv:GetSchools()                   -- { schools, categories }
dmv:IsOpen()                       -- boolean: a window is open
dmv:Close()                        -- closes the window
```

## Events

```lua
-- server
AddEventHandler('bxnde-dmvcreator:server:theoryFinished', function(src, category, passed, score, total) end)
AddEventHandler('bxnde-dmvcreator:server:practicalStarted', function(src, category) end)
AddEventHandler('bxnde-dmvcreator:server:practicalFinished', function(src, category, passed, errors, reason) end)
AddEventHandler('bxnde-dmvcreator:server:revoked', function(identifier, category, staffSrc) end)
AddEventHandler('bxnde-dmvcreator:server:settingsSaved', function() end)

-- client
AddEventHandler('bxnde-dmvcreator:client:examStarted', function(category) end)
AddEventHandler('bxnde-dmvcreator:client:examEnded', function(category, passed, reason) end)
AddEventHandler('bxnde-dmvcreator:client:menuOpened', function(view) end)
AddEventHandler('bxnde-dmvcreator:client:menuClosed', function(view) end)
```

Hooks that can stop or change an action are in `server/custom.lua` and `client/custom.lua`.

## Web development

```bash
cd web && npm ci
npm run dev     # browser preview: ?view=school | theory | result | hud | config&tab=exams&edit=B
npm run build
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>
