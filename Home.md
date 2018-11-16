Welcome to the index wiki!
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<title>19林沛雯数组</title>
</head>
<body>
<script type="text/javascript">
	var info;
	info= new Array(4);
	info[0]="1学号：1540665119";
	info[1]="2姓名：林沛雯";
	info[2]="3专业：数字媒体技术";
	info[3]="4班级：15数字媒体技术1班";
	document.write("学生信息：<br>"+info+"<br>");
	/*用push在数组尾部添加元素*/
	document.write("新增信息(使用push())：<br>");
	info.push("5学号：新增学号1","6姓名：新增姓名1","7专业：新增专业1","8班级：新增班级1")
	document.write(info+"<br>");
	/*splice删除信息*/
	document.write("删除信息1和7(使用splice())：<br>");
	info.splice(0,1);/*从第0个开始数起的1个数*/
	info.splice(5,1);/*在前面已经没有一个数的前提下“7专业：新增专业1”其实排在第5个位置*/
	document.write(info);
</script>
</body>
</html>