# Qwen Inference challenge 

The goal of this fun project is to get the best token/sec inference out of any model. We will start with Qwen3 small models and move towards megakernels, since this is a self-study project where I will be moving to level 2 of GPU tiling skills that I have been skipping. 

1. Start with basic inference of the Qwen model and benchmark without any library as those have default optimization that kills the intent of this whole project.
2. No quantization unless last resort
3. Explicitly using CuTile on 5090s
4. Benchmark first, then keep doing optimization. 
5. Have fun, not pressure.