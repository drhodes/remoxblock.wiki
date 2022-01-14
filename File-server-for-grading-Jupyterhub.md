For motivation, the following example jupyter notebook is used to help demonstrate user workflow,

***

![image](https://user-images.githubusercontent.com/84929/149561700-cbfe2af4-8669-44ac-9063-2ef28c4f31f3.png)

***

# Student Workflow

There are essentially three steps involved with the student workflow for this particular lab.

1) define the variable `q1`
2) define the variable `q2`
3) RUN the "Special Grading Cell" to dump the variables `q1` and `q2` out to an answer file in the directory of the notebook.  

(note: there may be a better approach to programing step 3) that doesn't require user intervention to create the grade file!)

# Creating the answer file

The answer file is exactly that, a file that has student answers. This file is transferred back to edx for grading. If the filename of the notebook is `Lab1.ipynb`, then the name of the answer file will be `Lab1.json`. The answer file is created by dumping json out to a file, [like so](https://github.com/drhodes/jupyter-answer-magic/blob/91f5a57182005cf36a83a931a16361f4868ac54c/custom_magic.py#L23):

```python
    # ...
    with open(fpath.name, 'w+') as f:
        json.dump(stored_lab_answers, f)
        print(f'>> variable {varname} is ready to grade')
    # ...
```

Generating that answer file is done entirely from the jupyter notebook. 

----

![image](https://user-images.githubusercontent.com/84929/149573567-3f063268-dbab-4672-869a-681d451042ad.png)

The fileserver sits between the jupyterhub user persistent volumes and the remoxblock on the edx backend.  Fileserver takes a POST request  with data: `(userid, answerpath)`.  

- `userid`: an edx anonymized user id, [(how it is generated)](https://github.com/drhodes/remoxblock/blob/main/remoxblock/remoxblock/util.py)
- `answerpath`: Full absolute path to `$answerfile.json`

kubernetes may need the full anonymized userid. If so, no problem! That can be included as part of the POST request or whatever else is needed.
