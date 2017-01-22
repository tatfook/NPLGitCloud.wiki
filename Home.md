# Welcome to the NPLGitCloud wiki!


## TODO: 

- instead of `require("gitcore")`, can you repackage the dll as an NPL C/C++ plugin, please see ParacraftSDK for demo. 
- try to use CMAKE for automated build (instead of MAKEFILE), and include the build process of libgit2 if possible (as git external). 
- consider using travisci for the build process of cmake based c/cpp project. see NPLRuntime for details. 


Create a file called `script/apps/GitCloud/git.lua`

```lua
local dllname = "GitcorePlugin.dll";
local git = commonlib.gettable("git");

local callbacks = {};
local id = 0;

local function InvokeGitMethodAsync(name, params, callbackFunc)
   id = id + 1;
   callbacks[id] = {callback = callbackFunc, timeout = nil}
   NPL.activate(dllname, {name=name, params=params, callback_id = id})
end

-- create a new respositary
function git.repoInit(reposName, isBare, callbackFunc)
   InvokeGitMethodAsync(reposName, {reposName=reposName, isBare=isBare}, function(msg)
      callbackFunc(msg.isSucceed);
   end)
end

-- TODO: other functions

local function activate()
   local msg = msg;
   if(msg.callback_id and callbacks[id]) then
      callbacks[id].callback(msg);
      callbacks[id] = nil;
   end
end

NPL.this(activate)
```