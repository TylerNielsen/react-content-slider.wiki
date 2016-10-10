#PSA: Slider/Carousel Dos and Don'ts
<b>Sliders, in most cases, should NOT be used for critical and diverse content.</b> There is much evidence to suggest that users react negatively to sliders and the content frequently gets ignored - particularly when they auto-advance (which is why this component class has NO auto-advancing feature built in) Ref: https://www.nngroup.com/articles/auto-forwarding.

<b>So why did you make react component to make content sliders?</b><br/>
Valid question - for a few reasons:
1. I wanted a simple element to allow me to play with ReactJS, which I was newish to when I created this.
2. Despite the statements above, sliders are SUPER prevalent across the web, and I've created them on different occasions - so if I'm going to make them, I want an easy solution.
3. There are still instances where sliders can be a good choice (as long as you don't auto advance them!)

<b>Ok, so where SHOULD sliders be utilized?</b>
Here are some of my own <i>personal</i> rules:


#Description
Coming soon!

#Implementation
1. Download the src folder from GitHub (no npm package yet).
2. Import/include the sliders.js folder wherever you intend to render your slider.
3. Create a component class that renders a single "slide". This data will come from an object prop passed in called "content". Example here:

		var React = require('react');
		var ReactCSSTransitionReplace = require('react-css-transition-replace');

		var SimpleTemplate = React.createClass({
			propTypes: {  //Since these props are introduced via createElement, making them required produces an error.
				content: React.PropTypes.object,
				currentItem: React.PropTypes.number
			},

			render: function () {
				var title = this.props.content.title;
				var body = this.props.content.body;

				return (
					<ReactCSSTransitionReplace
				        transitionName="fade-wait"
		                        transitionEnterTimeout={1000}
				        transitionLeaveTimeout={1000}>
						<div key={this.props.currentItem}>
							<span className="mySlider-title">{title}</span>
							<br />
							<span>{body}</span>
						</div>
					</ReactCSSTransitionReplace>
				);
			}
		});

		module.exports = SimpleTemplate;

