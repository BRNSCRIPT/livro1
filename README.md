local Players = game:GetService("Players")

local player = Players.LocalPlayer

local char
local hrp

local function updateCharacter()
    char = player.Character or player.CharacterAdded:Wait()
    hrp = char:WaitForChild("HumanoidRootPart")
end

updateCharacter()

player.CharacterAdded:Connect(function()
    task.wait(1)
    updateCharacter()
end)

local map_min = Vector3.new(-500, 45, -500)
local map_max = Vector3.new(500, 45, 500)

local function get_randompos()
    return Vector3.new(
        math.random(map_min.X, map_max.X),
        map_min.Y,
        math.random(map_min.Z, map_max.Z)
    )
end

local function teleportTo(position)
    if hrp and hrp.Parent then
        hrp.CFrame = CFrame.new(position)
    end
end

while task.wait(0.5) do
    if not char or not hrp then
        continue
    end

    local foundTarget = false

    local folder = workspace:FindFirstChild("GrimoriosLocal")

    if folder then
        for _, template in ipairs(folder:GetChildren()) do
            if template.Name == "GrimorioTemplate" then

                for _, obj in ipairs(template:GetDescendants()) do
                    if obj:IsA("MeshPart") and obj.Name == "Base" then

                        foundTarget = true

                        teleportTo(obj.Position + Vector3.new(0, 3, 0))

                        task.wait(1.5)

                        break
                    end
                end
            end

            if foundTarget then
                break
            end
        end
    end

    if not foundTarget then
        teleportTo(get_randompos())
        task.wait(2)
    end
end
