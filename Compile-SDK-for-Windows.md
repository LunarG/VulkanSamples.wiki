:: Compile first Glslang and Spirv after Samples <br/>
cd %VULKAN_SDK% <br/>
cd glslang <br/>
md build <br/>
cd build <br/>
cmake -G "Visual Studio 14 Win64" .. <br/>
devenv glslang.sln <br/>
cd ..\\.. <br/>
cd spirv-tools <br/>
md build <br/>
cd build <br/>
cmake -G "Visual Studio 14 Win64" .. <br/>
devenv spirv-tools.sln <br/>
cd ..\\.. <br/>
cd samples <br/>
md build <br/>
cd build <br/>
pause <br/>
cmake -G "Visual Studio 14 Win64" .. <br/>
devenv vulkan_samples.sln <br/>

