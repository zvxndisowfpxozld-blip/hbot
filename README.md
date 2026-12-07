```lua
script_name('Бот продавца хотдогов')
script_author('Lokapon')

require('lib.moonloader')

local bot_hotdog = false

sampRegisterChatCommand('hbot', function()
    if isCharInAnyCar(PLAYER_PED) and getCarModel(storeCarCharIsInNoSave(PLAYER_PED)) == 588 then
        bot_hotdog = not bot_hotdog
        sampAddChatMessage(bot_hotdog and 'Бот продавца хотдогов начал свою работу.' or 'Бот продавца хотдогов закончил свою работу.', -1)
    else
        sampAddChatMessage('Вы не сидите в машине продавца хотдогов.', -1)
        bot_hotdog = false
    end
end)

function main()
    repeat wait(0) until isSampAvailable()
    sampAddChatMessage('Бот продавца хотдогов загружен | Команда /hbot | Автор Lokapon', -1)
    while true do
        wait(0)
        if bot_hotdog then
            if isCharInAnyCar(PLAYER_PED) and getCarModel(storeCarCharIsInNoSave(PLAYER_PED)) == 588 then
                for id = 0, 1000 do
                    if check(id) then
                        wait(4000)
                        if check(id) then
                            sampSendChat('/selleat ' .. id)
                            wait(10000)
                        end
                    end
                end
            else
                sampAddChatMessage('Вы вышли из машины продавца хотдогов.', -1)
                bot_hotdog = false
            end
        end
    end
end


function check(id)
    local result, ped = sampGetCharHandleBySampPlayerId(id)
    if result and doesCharExist(ped) then
        local mx, my, mz = getCharCoordinates(PLAYER_PED)
        local cx, cy, cz = getCharCoordinates(ped)
        local distance = getDistanceBetweenCoords3d(mx, my, mz, cx, cy, cz)
        if distance <= 8 then
            return true      
        end
    end
end
```
