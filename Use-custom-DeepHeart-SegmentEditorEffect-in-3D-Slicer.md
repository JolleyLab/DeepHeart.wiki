## Prerequisites (extensions in 3D Slicer)

1. MONAILabel (ExtensionManager)
2. SlicerHeart (ExtensionManager)
3. ValveSegmentation (https://github.com/JolleyLab/SlicerHeartCollaborators/tree/master/ValveSegmentation)
4. DeepHeart (https://github.com/JolleyLab/DeepHeart/tree/main/slicer/DeepHeart)
5. ExportHeartData https://github.com/JolleyLab/DeepHeart/tree/main/slicer/ExportHeartData

## Use from the ValveSegmentation module

1. Select mid-systolic heart valve (assuming that annulus has already been placed including APSL landmarks)
2. Select `DeepHeart` SegmentEditorEffect

![image](https://user-images.githubusercontent.com/10195822/151846374-847b1f06-fd46-4239-af3c-9e84e3fa0cc9.png)

3. [CHOP Internal] Use http://reslnjolleyws01.chop.edu:8899/ as the server and click the refresh button.

You will see eligible models for the selected heart valve for running inference in the Model dropdown. If none are available, there might be a chance that the selected valve type or phase is not supported yet.

![Screen Shot 2022-01-31 at 12 53 31 PM](https://user-images.githubusercontent.com/10195822/151846785-03db98d7-124d-4dca-befd-6f2b441bd272.png)

4. Click the Run button and wait until finished. 
